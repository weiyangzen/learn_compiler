# Research: sources/linux/drivers/pinctrl/stm32/pinctrl-stm32f746.c

## Purpose

This file supplies the STM32F746 pin/function metadata for the shared STM32 pinctrl driver. It enumerates 168 pins from `PA0` through `PK7` and records each pin's supported alternate functions so device-tree pin states can be translated into STM32 GPIO alternate-function register programming.

The STM32F746 table includes common F7 peripheral mappings such as GPIO, timers, SPI/I2S, I2C, USART/UART, CAN, Ethernet, USB OTG FS/HS and ULPI, DCMI, FMC, LCD, SAI, SDIO, QUADSPI, debug functions, `EVENTOUT`, and `ANALOG`.

## Important APIs and Data Structures

- `static const struct stm32_desc_pin stm32f746_pins[]` is the per-SoC pin database. Every entry wraps `PINCTRL_PIN(id, name)` with a sequence of `STM32_FUNCTION` mappings for that pin.
- `STM32_FUNCTION(index, name)` maps a hardware AF selector to a signal name or aliases. GPIO uses selector `0`, while `EVENTOUT` and `ANALOG` appear at selectors `16` and `17`.
- `static struct stm32_pinctrl_match_data stm32f746_match_data` exposes `.pins` and `.npins` to the common probe.
- `static const struct of_device_id stm32f746_pctrl_match[]` binds the table to `compatible = "st,stm32f746-pinctrl"`.
- `static struct platform_driver stm32f746_pinctrl_driver` is the registration shell using the shared `.probe = stm32_pctl_probe`.
- `stm32f746_pinctrl_init()` registers the platform driver from an `arch_initcall`.

## Control Flow

The only local runtime path is platform-driver registration. `arch_initcall(stm32f746_pinctrl_init)` registers `stm32f746_pinctrl_driver`; the platform bus then matches device-tree nodes with `st,stm32f746-pinctrl`. The match entry points at `stm32f746_match_data`, and the common `stm32_pctl_probe` code consumes the static pin array to register the pinctrl provider.

Pin selection, group creation, GPIO range setup, and register programming are all performed by shared STM32 pinctrl code. This file acts as immutable lookup data for that common control flow.

## Dependencies

The source depends on `linux/init.h`, `linux/of.h`, and `linux/platform_device.h` for kernel initialization and platform/OF registration. It depends on `pinctrl-stm32.h` for STM32-specific data structures, macros, and `stm32_pctl_probe`.

The alternate-function table depends on STM32F746 silicon documentation. The function selector numbers must align with hardware AF register encodings; the shared driver has no local knowledge here to correct an incorrect table entry.

## Integration Points

The device-tree compatible string `st,stm32f746-pinctrl` is the primary external interface. Board DTS files use this compatible on the pinctrl node and describe peripheral pin states whose pins and functions must appear in `stm32f746_pins`.

The file supports integration with peripheral drivers for display, camera, storage, external memory, Ethernet, USB, serial, audio, and timer/PWM functions by exposing the valid SoC pinmux names to the Linux pinctrl subsystem. It also integrates with the generic pinctrl core through the common STM32 driver's registration path.

## Risks

The table is large and sensitive to exact numeric AF selectors, so transcription errors can cause runtime pinmux failures without compile-time warnings. Missing aliases can also prevent valid device-tree states from resolving if board files use a signal name not represented in the table.

All 168 descriptors are present from pin ID 0 through 167, but this file does not model package bond-out restrictions. A valid SoC pin entry may still be unusable on a specific board package.

Because the executable code is minimal and shared, local risk concentrates around metadata: compatible-string drift, incorrect `.data` pointer association, or function-table divergence from hardware. Any such problem affects all boards that select `st,stm32f746-pinctrl`.

## Test and Build Signals

Build testing should ensure this file compiles with the STM32 pinctrl driver and that all macro initializers are accepted by the compiler. Static checks should verify that `stm32f746_match_data` points to `stm32f746_pins` and that the OF match table points back to this match data.

Runtime testing should boot an STM32F746 board and confirm that the pinctrl node probes, GPIO ranges appear, and representative DTS pin states can be applied. High-value smoke tests include UART console, Ethernet, USB, LCD, DCMI, FMC, SDIO, QUADSPI, I2C, SPI/I2S, and SAI configurations, with kernel logs checked for failed pin or function lookup messages.
