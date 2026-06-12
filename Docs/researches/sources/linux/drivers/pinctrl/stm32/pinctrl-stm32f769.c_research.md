# Research: sources/linux/drivers/pinctrl/stm32/pinctrl-stm32f769.c

## Purpose

This file defines the STM32F769 pin descriptor table consumed by the common STM32 pinctrl driver. It provides 168 pin descriptors from `PA0` through `PK7` and maps each pin to the hardware alternate functions supported by STM32F769. The file's executable code only registers a platform driver for the `st,stm32f769-pinctrl` compatible.

The STM32F769 table has a broad F7 feature surface, including GPIO, timers, SPI/I2S, I2C, USART/UART, CAN, Ethernet, USB OTG and ULPI, DCMI, FMC, LCD, SDIO, SAI, QUADSPI, DFSDM, debug, `EVENTOUT`, and `ANALOG` functions.

## Important APIs and Data Structures

- `static const struct stm32_desc_pin stm32f769_pins[]` is the file's main artifact. It is a compile-time array of pin descriptors and function mappings.
- `PINCTRL_PIN(id, name)` gives each pin its Linux pinctrl ID and display name; `STM32_PIN(...)` wraps that descriptor with the STM32-specific function list.
- `STM32_FUNCTION(index, name)` gives the STM32 alternate-function selector and one or more signal names reachable through that selector. GPIO is selector `0`; `EVENTOUT` and `ANALOG` are selectors `16` and `17`.
- `static struct stm32_pinctrl_match_data stm32f769_match_data` passes the array and count to the shared probe.
- `static const struct of_device_id stm32f769_pctrl_match[]` maps `st,stm32f769-pinctrl` to the match data.
- `static struct platform_driver stm32f769_pinctrl_driver` uses `.probe = stm32_pctl_probe`, relying on the shared STM32 implementation for all real pinctrl behavior.
- `stm32f769_pinctrl_init()` performs platform-driver registration at `arch_initcall` time.

## Control Flow

Initialization starts with `arch_initcall(stm32f769_pinctrl_init)`, which calls `platform_driver_register`. When a device-tree node matches `st,stm32f769-pinctrl`, Linux calls the shared `stm32_pctl_probe` function with access to `stm32f769_match_data`. The common probe path registers pins, functions, groups, GPIO support, and pin configuration using the descriptors in `stm32f769_pins`.

No pin-selection logic, error handling, or register writes are implemented locally. The source file is effectively a static data provider plus a platform-driver declaration.

## Dependencies

The file includes kernel headers for initcalls, OF matching, and platform devices: `linux/init.h`, `linux/of.h`, and `linux/platform_device.h`. It includes `pinctrl-stm32.h` for the STM32 descriptor model, initializer macros, and `stm32_pctl_probe`.

The table depends on the STM32F769 alternate-function matrix. Since selector numbers are hardware values, any mismatch between this source and the reference manual will be propagated directly into runtime mux programming by the shared driver.

## Integration Points

The direct integration point is the device-tree compatible `st,stm32f769-pinctrl`. Board pinctrl nodes using this compatible select `stm32f769_match_data`, and child pin state definitions must use pin names and function names represented in `stm32f769_pins`.

Indirectly, this file enables many peripheral drivers to function on STM32F769 boards by making their pinmux choices visible to the pinctrl subsystem. The DFSDM, QUADSPI, SAI, LCD, DCMI, FMC, Ethernet, USB, serial, SPI/I2S, I2C, timer, and SDIO mappings are especially relevant for board bring-up.

## Risks

The main risk is metadata drift from hardware documentation. The STM32F769 table has more function mappings than the adjacent F746 file, including DFSDM and expanded peripheral aliases, so copying from related SoCs without checking differences can introduce subtle pinmux bugs.

The file does not enforce package availability or board routing constraints. A function can be valid in this SoC-level table but still unavailable on a package or board. Device-tree authors must avoid selecting unavailable pins.

Because the shared probe code trusts the match data, an incorrect `.data` pointer or compatible string would make the entire pinctrl node fail to bind or bind to the wrong table. Table entries with duplicate or incorrect names can also affect pin/function lookup at runtime.

## Test and Build Signals

Compiler coverage of this file should catch initializer syntax errors and missing definitions from `pinctrl-stm32.h`. Static review should verify the OF match table, driver name, and match-data pointer all use the `stm32f769` variant consistently.

Runtime validation should boot a board with `st,stm32f769-pinctrl`, check that the pinctrl provider and GPIO banks register, and exercise representative pin states for UART console, I2C, SPI/I2S, SAI, DFSDM, QUADSPI, SDIO, Ethernet, USB, LCD, DCMI, and FMC. Kernel logs should be checked for unresolved pin or function names during pinctrl state selection.
