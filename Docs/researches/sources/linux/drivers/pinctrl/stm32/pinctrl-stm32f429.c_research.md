# Research: sources/linux/drivers/pinctrl/stm32/pinctrl-stm32f429.c

## Purpose

This file provides the STM32F429-specific pin description database for the shared STM32 Linux pinctrl driver. It enumerates 168 logical pins, numbered 0 through 167 from `PA0` through `PK7`, and lists the alternate functions that the SoC pinmux can select for each pin. The file does not implement muxing or GPIO register operations itself; it supplies static SoC metadata and registers a platform driver binding for the `st,stm32f429-pinctrl` device-tree compatible.

The described function set covers the STM32F429 peripheral surface visible on the package pinout, including GPIO, timers, SPI/I2S, I2C, USART/UART, CAN, Ethernet MII/RMII, USB OTG FS/HS and ULPI, DCMI, FMC, LCD, SAI, SDIO, debug pins, `EVENTOUT`, and `ANALOG`.

## Important APIs and Data Structures

- `static const struct stm32_desc_pin stm32f429_pins[]` is the central data structure. Each entry is built with `STM32_PIN(PINCTRL_PIN(id, name), ...)` and contains the Linux pinctrl pin descriptor plus the STM32 alternate-function table for that pin.
- `STM32_FUNCTION(index, name)` records an alternate-function selector value and the signal names exposed at that selector. Function selector `0` is consistently GPIO, `16` is `EVENTOUT`, and `17` is `ANALOG`; intermediate values map to chip peripherals.
- `static struct stm32_pinctrl_match_data stm32f429_match_data` exposes `.pins = stm32f429_pins` and `.npins = ARRAY_SIZE(stm32f429_pins)` to the common driver.
- `static const struct of_device_id stm32f429_pctrl_match[]` binds the compatible string `st,stm32f429-pinctrl` to the match data.
- `static struct platform_driver stm32f429_pinctrl_driver` delegates `.probe` to the shared `stm32_pctl_probe` implementation.
- `stm32f429_pinctrl_init()` registers the platform driver at `arch_initcall` time.

## Control Flow

At kernel init, `arch_initcall(stm32f429_pinctrl_init)` calls `platform_driver_register(&stm32f429_pinctrl_driver)`. The platform bus matches device-tree nodes with `compatible = "st,stm32f429-pinctrl"` against `stm32f429_pctrl_match`. On match, the platform core invokes `stm32_pctl_probe`, which retrieves `stm32f429_match_data` from the OF match entry and uses the `stm32f429_pins` array to register pins, groups, functions, and GPIO integration through the common STM32 pinctrl code.

There is no dynamic branch logic in this file apart from platform-driver registration. Runtime behavior is driven by the shared driver and device-tree pin configuration nodes that reference the pin/function metadata defined here.

## Dependencies

This file includes `linux/init.h`, `linux/of.h`, and `linux/platform_device.h` for initcall, device-tree matching, and platform-driver registration. It depends on local header `pinctrl-stm32.h` for `struct stm32_desc_pin`, `struct stm32_pinctrl_match_data`, `STM32_PIN`, `STM32_FUNCTION`, and the declaration of `stm32_pctl_probe`.

The function table is also implicitly dependent on the STM32F429 reference manual and datasheet pin alternate-function mapping. The values must match the hardware AF selector numbers consumed by the shared driver when programming GPIO alternate-function registers.

## Integration Points

The primary integration point is the device tree: a board using STM32F429 must expose a pinctrl node compatible with `st,stm32f429-pinctrl`. Peripheral nodes then select pin states that resolve through the common STM32 pinctrl parser into pin/function pairs from this table.

The file integrates with the Linux pinctrl and GPIO subsystems only through `stm32_pctl_probe` and `stm32_pinctrl_match_data`. It also indirectly supports board drivers for Ethernet, USB, display, camera, serial, storage, and memory-controller peripherals by making their SoC-specific pinmux functions available to device-tree pin states.

## Risks

The main risk is table accuracy. A wrong AF selector, missing signal alias, or pin number mismatch can silently route a peripheral to the wrong hardware function or make a valid board pin state fail to resolve. The table is large and repetitive, so copy/paste errors are plausible.

The file declares a dense pin range through `PK7`, so consumers may assume all listed pin descriptors exist. There is no package-specific filtering in this file; unavailable pins for a board/package must be handled by board design and device-tree usage rather than local package logic.

Because probe behavior is shared, local changes to only this file generally affect device-tree compatibility and pin availability rather than core pinctrl algorithms. Renaming the compatible string or driver name would break binding with existing STM32F429 device trees.

## Test and Build Signals

Compile coverage should include this file through the STM32 pinctrl driver build configuration and catch syntax errors in the macro-heavy initializer. Useful static signals include successful expansion of all `STM32_PIN` and `STM32_FUNCTION` entries and no duplicate or malformed struct initializers.

Runtime validation requires booting an STM32F429 device-tree configuration and confirming that the pinctrl platform device probes, GPIO banks register, and representative pin states for serial, Ethernet, USB, LCD, DCMI, FMC, and SDIO peripherals can be selected. Device-tree binding tests or boot logs should show successful matching on `st,stm32f429-pinctrl` and no pin/function lookup failures from the common STM32 pinctrl driver.
