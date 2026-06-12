# Research: sources/linux/drivers/pinctrl/stm32/pinctrl-stm32h743.c

## Purpose

This file provides the STM32H743 pinctrl metadata for the common STM32 pinctrl driver. It declares 168 pins from `PA0` through `PK7` and maps them to the STM32H743 alternate-function selectors and signal names. It registers that database for device-tree nodes compatible with `st,stm32h743-pinctrl`.

Compared with the F4/F7 tables in this directory, the STM32H743 table reflects the H7 peripheral mix, including GPIO, timers, HRTIM, SPI/I2S, I2C, USART/UART, CAN/FDCAN-style signal naming where present, Ethernet, USB OTG and ULPI, DCMI, FMC, LCD, QUADSPI, DFSDM, SAI, SDMMC, comparator/timer break inputs, debug functions, `EVENTOUT`, and `ANALOG`.

## Important APIs and Data Structures

- `static const struct stm32_desc_pin stm32h743_pins[]` is the SoC-specific pin/function database. It is the only large data structure in the file and is consumed by shared STM32 pinctrl code.
- `PINCTRL_PIN(id, name)` assigns the Linux pinctrl ID and symbolic pin name; `STM32_PIN(...)` attaches the STM32 alternate-function entries.
- `STM32_FUNCTION(index, name)` records a hardware AF selector and signal names. Selector `0` is GPIO, selector `16` is `EVENTOUT`, and selector `17` is `ANALOG`; H7-specific peripherals occupy the remaining selector slots.
- `static struct stm32_pinctrl_match_data stm32h743_match_data` exposes `.pins = stm32h743_pins` and `.npins = ARRAY_SIZE(stm32h743_pins)`.
- `static const struct of_device_id stm32h743_pctrl_match[]` binds `st,stm32h743-pinctrl` to the H743 match data.
- `static struct platform_driver stm32h743_pinctrl_driver` delegates probing to `stm32_pctl_probe`.
- `stm32h743_pinctrl_init()` registers the platform driver via `arch_initcall`.

## Control Flow

The local control flow is short. `stm32h743_pinctrl_init()` is invoked as an architecture initcall and registers `stm32h743_pinctrl_driver`. When the platform bus matches a device-tree node with `compatible = "st,stm32h743-pinctrl"`, the OF match entry supplies `stm32h743_match_data`; `stm32_pctl_probe` then registers the pinctrl provider using `stm32h743_pins`.

Runtime pin selection, group/function creation, GPIO integration, and register writes are handled by the shared STM32 pinctrl implementation. This file only determines which pins and functions that shared logic can expose for STM32H743.

## Dependencies

The file includes `linux/init.h`, `linux/of.h`, and `linux/platform_device.h`, plus the local `pinctrl-stm32.h` header. The local header supplies the descriptor structures, STM32 initializer macros, and shared probe function.

The table content depends on STM32H743 hardware documentation. The H7 family has alternate-function differences from F4/F7 parts, so selector values and signal names must not be inferred blindly from adjacent files.

## Integration Points

The device-tree compatible `st,stm32h743-pinctrl` is the external binding surface. Board DTS files use that compatible to select this pin table, then define pin states for peripheral nodes using the pin and function names listed in `stm32h743_pins`.

This file indirectly supports H743 peripheral drivers by providing their pinmux options to Linux pinctrl. High-impact integrations include SDMMC, FMC, QUADSPI, LCD, DCMI, Ethernet, USB, SAI, DFSDM, SPI/I2S, I2C, serial ports, timers, HRTIM, and comparator/timer break inputs.

## Risks

The table is the largest in this work group by function count, so the risk of transcription mistakes is high. A wrong AF selector, stale F7-era signal name, or omitted H7-specific alias can break board pinctrl states while still compiling cleanly.

The file has no package-gating logic. It describes the SoC-level mux matrix, not whether a particular package bonds out every listed pin. Board DTS files remain responsible for selecting pins that exist on the actual hardware.

The common driver trusts `stm32h743_match_data`; an incorrect compatible string or wrong `.data` association would prevent proper probing or expose an incorrect pin table. Since H743 peripherals differ from F4/F7, cross-family copy/paste errors are especially risky around SDMMC, HRTIM, DFSDM, SAI, QUADSPI, and timer break/comparator functions.

## Test and Build Signals

Build testing should compile this file with the STM32 pinctrl subsystem and catch macro initializer errors. Static review should confirm consistent `stm32h743` naming in the pin array, match data, OF table, driver name, and init function.

Runtime validation should boot an STM32H743 board, verify successful matching of `st,stm32h743-pinctrl`, and confirm GPIO bank registration. Representative pinctrl state tests should cover UART console, I2C, SPI/I2S, SDMMC, QUADSPI, FMC, LCD, DCMI, Ethernet, USB, SAI, DFSDM, timers/HRTIM, and analog-capable pins. Kernel logs should be checked for failed pin/function lookups and pinctrl state selection errors.
