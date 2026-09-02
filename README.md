# Diansai-H-stm32

2025 年全国大学生电子设计竞赛 H 题相关 STM32 控制工程，当前实现聚焦于 **STM32F103 + K230 视觉 + 二维步进电机云台**，不包含循迹底盘功能。

## 项目范围

- 主控：STM32F103 系列（以 `Smartcar1.0.ioc` 和 CubeMX 生成配置为准）
- 开发方式：STM32CubeMX 生成 HAL 工程，使用 CMake + Ninja 构建
- 视觉输入：K230，通过 UART + DMA 接收目标相对偏差
- 执行机构：两个云台步进电机，支持速度模式和相对位置模式
- 人机界面：128×64 OLED，显示水平/垂直误差与 PID 输出
- 辅助传感器：JY62 姿态模块接口、编码器/位置控制接口

本仓库只维护该 STM32 工程；K230 端视觉算法、机械结构和其他底盘工程不属于本项目的编译目标。

## 系统结构

```text
K230 视觉
    │ UART DMA：13 字节帧
    ▼
Core/Src/k230_uart.c  ──► pan_error / tilt_error
    │
    ├── Core/Src/gimbal_driver.c  ──► X/Y 云台步进电机
    ├── PID_Compute()             ──► 速度输出限幅
    └── BSP/Src/OLED.c            ──► OLED 状态显示

编码器/定时器 ──► motor.c / position_control.c ──► 位置与角度控制
```

主循环在 `Core/Src/main.c` 中完成 K230 数据轮询；收到新帧后计算 pan/tilt PID，并通过云台驱动发送带符号速度指令。位置控制代码保留了距离、方向、角度修正和紧急停止接口，便于后续扩展完整赛题流程。

## K230 通信协议

K230 接收帧长度固定为 13 字节：

```text
AA 0D pan_sign pan_error tilt_sign tilt_error checksum ...
```

实际字段解析以 `Core/Inc/k230_uart.h` 和 `Core/Src/k230_uart.c` 为准。接收采用 UART DMA，应用层在主循环调用 `K230_UART_Poll()`；校验通过后更新 `k230_data`，并置 `is_updated` 标志。

## 云台控制

云台驱动位于 `Core/Src/gimbal_driver.c` / `Core/Inc/gimbal_driver.h`：

- 下云台（Pan）地址：`0xE0`
- 上云台（Tilt）地址：`0xE1`
- 支持速度控制、相对位置控制和停止
- PID 输出通过 `Gimbal_Run_Signed()` 转换为方向和速度
- 输出速度限制为电机协议允许范围，具体参数见驱动实现

位置控制位于 `Core/Src/position_control.c`，默认换算为 `7.142857 pulse/mm`，该值必须根据实际丝杆、减速比和细分设置重新标定。

## 工程目录

| 路径 | 说明 |
| --- | --- |
| `Core/Inc` | 应用头文件、HAL 外设接口和控制器声明 |
| `Core/Src` | 主循环、K230、云台、位置、电机和 CubeMX 源码 |
| `BSP/Inc` / `BSP/Src` | OLED、字库和延时板级驱动 |
| `Drivers/` | STM32F1 HAL、CMSIS 和 CMSIS-DSP 依赖 |
| `cmake/` | STM32CubeMX CMake 支持和 ARM GCC 工具链文件 |
| `CMakePresets.json` | Debug/Release 等预设 |
| `Smartcar1.0.ioc` | STM32CubeMX 外设和引脚配置 |
| `STM32F103XX_FLASH.ld` | Flash 链接脚本 |

## 构建环境

需要安装并加入 PATH：

- CMake 3.22 或更高版本
- Ninja
- `arm-none-eabi-gcc`、`arm-none-eabi-objcopy` 等 GNU Arm Embedded 工具

在仓库根目录执行：

```bash
cmake --preset Debug
cmake --build --preset Debug
```

产物默认位于 `build/Debug/`。发布构建可使用：

```bash
cmake --preset Release
cmake --build --preset Release
```

如果只使用 STM32CubeIDE，可导入 `.project` 或按 `.ioc` 重新生成工程；修改外设时优先编辑 `Smartcar1.0.ioc`，再重新生成 CubeMX 文件，并检查 CMake 源文件列表是否同步。

## 烧录与调试

1. 根据实际硬件连接 ST-Link/SWD。
2. 使用对应的 `.elf`/`.hex` 文件烧录。
3. 上电后观察 OLED 是否显示 K230 的 X/Y 误差。
4. 先断开云台机械负载验证方向、限位和停止命令，再逐步提高 PID 输出。
5. 若无视觉数据，检查 UART 波特率、DMA、中断、帧头 `AA 0D` 和校验和。

## 调参与安全注意事项

- `pan_pid`、`tilt_pid` 位于 `gimbal_driver.c`，先设置较小输出限幅再调 Kp/Ki/Kd。
- `PULSES_PER_MM` 只是当前机械参数，不应视为通用常量。
- 云台限位和急停必须在无负载状态验证；步进电机失步时软件位置可能与实际位置不一致。
- 激光、云台和视觉调试应佩戴适当防护并设置硬件断电/急停措施。

## 当前限制

- 当前主循环实现的是 K230 目标偏差到云台速度的闭环控制，完整多段赛题任务流程仍保留在注释/扩展接口中。
- 未提供跨平台 CI；构建依赖本机 ARM GCC、HAL/CMSIS 源码和 Ninja。
- `Drivers/` 中包含较大的第三方 CMSIS 内容，升级时应保持 HAL、启动文件和链接脚本版本一致。
