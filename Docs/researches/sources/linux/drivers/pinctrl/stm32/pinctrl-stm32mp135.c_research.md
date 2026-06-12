# Research: sources/linux/drivers/pinctrl/stm32/pinctrl-stm32mp135.c

## Purpose

This file provides the STM32MP135-specific pin description table and platform-driver binding for the shared STM32 pinctrl driver. It enumerates 135 SoC pins, from `PA0` through `PI7` with gaps matching the hardware numbering, and assigns each pin its alternate-function names through `STM32_FUNCTION()` entries. The shared implementation in `pinctrl-stm32.h` and its companion driver code consume this data to expose Linux pinctrl, GPIO, and device-tree muxing for `st,stm32mp135-pinctrl`.

## Important APIs and Data Structures

- `static const struct stm32_desc_pin stm32mp135_pins[]`: the core SoC pin database. Each entry uses `STM32_PIN(PINCTRL_PIN(number, name), ...)` and then one or more alternate functions.
- `PINCTRL_PIN()`: gives the Linux pin number and symbolic name used by the pinctrl core.
- `STM32_FUNCTION(index, name)`: records alternate-function selector values and function labels such as timers, UARTs, SPI/I2S, I2C, Ethernet, FMC, LCD, DCMIPP, boot pins, HDP, and `ANALOG`.
- `static struct stm32_pinctrl_match_data stm32mp135_match_data`: hands the pin table and `ARRAY_SIZE()` count to the common STM32 probe path and enables `.secure_control = true`.
- `static const struct of_device_id stm32mp135_pctrl_match[]`: maps `"st,stm32mp135-pinctrl"` to the match data.
- `static struct platform_driver stm32mp135_pinctrl_driver`: registers the common `stm32_pctl_probe` callback under the `stm32mp135-pinctrl` driver name.

## Control Flow

There is no runtime mux algorithm in this file. At boot, `arch_initcall(stm32mp135_pinctrl_init)` calls `platform_driver_register()`. When a matching platform device is found, the platform core invokes `stm32_pctl_probe` from the shared STM32 pinctrl implementation. That shared probe receives `stm32mp135_match_data` through the OF match table, registers all pins and functions, and applies suspend/resume hooks through `SET_LATE_SYSTEM_SLEEP_PM_OPS(stm32_pinctrl_suspend, stm32_pinctrl_resume)`.

## Dependencies

The file depends on Linux platform-driver and OF infrastructure via `<linux/init.h>`, `<linux/of.h>`, and `<linux/platform_device.h>`. It also depends on `pinctrl-stm32.h` for `struct stm32_desc_pin`, `struct stm32_pinctrl_match_data`, the STM32 pin/function macros, and the common probe and PM callback declarations.

## Integration Points

Device trees select this data with the `st,stm32mp135-pinctrl` compatible. The common STM32 pinctrl driver interprets the pin/function table for pinctrl state parsing and GPIO integration. Peripheral drivers indirectly rely on the string names and alternate-function indexes here when their device-tree pin states request UART, I2C, SPI, Ethernet, LCD, camera, FMC, timer, SAI, DFSDM, QUADSPI, or analog modes.

## Risks

The main risk is data accuracy: an incorrect pin number, alternate-function selector, or function label can silently route a board signal to the wrong hardware block. The file uses plain `STM32_PIN` rather than package-qualified entries, so package-specific absence must be handled elsewhere or through board descriptions. The `.secure_control = true` flag means the common driver may need secure-world cooperation for protected pin registers; platform firmware mismatches can make otherwise valid pin states fail.

## Test and Build Signals

Build coverage comes from compiling the STM32 pinctrl driver in a kernel configuration that includes this platform. Compile-time failures would expose missing STM32 macros or common-driver symbols. Runtime signals include successful probe of a `st,stm32mp135-pinctrl` device, visible pin groups/functions under pinctrl debugfs when enabled, correct suspend/resume callback registration, and board-level validation that requested device-tree pin states drive the expected pins.
