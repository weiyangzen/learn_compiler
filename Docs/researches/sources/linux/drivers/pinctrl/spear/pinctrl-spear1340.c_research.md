# Research: sources/linux/drivers/pinctrl/spear/pinctrl-spear1340.c

## Purpose

This file provides the ST SPEAr1340 pinctrl/pinmux machine data and platform driver. It covers pins 0 through 251, including the common 0-245 SPEAr range and six explicit PLGPIO pins. The driver describes SPEAr1340's two-level pad mux model: first choosing GPIO versus peripheral use, then selecting primary versus alternate peripheral use for shared pads.

The file registers a static table-driven pinctrl description with the shared SPEAr pinctrl core under the device-tree compatible string `st,spear1340-pinmux`.

## Important APIs/Data Structures

- `spear1340_pins` declares the pinctrl-visible pins using `SPEAR_PIN_0_TO_101`, `SPEAR_PIN_102_TO_245`, and explicit `PINCTRL_PIN(246..251, "PLGPIO...")` entries.
- `PAD_FUNCTION_EN_1` through `PAD_FUNCTION_EN_8` represent the first mux level: pads as GPIO or peripheral.
- `PAD_SHARED_IP_EN_1` and `PAD_SHARED_IP_EN_2` represent the second mux level: primary or alternate peripheral selection.
- Numerous `*_MASK` and `*_VAL` macros encode the bits for FSMC, keyboard, SPDIF, timers, PWM, VIP/camera, SMI, SSP, UART, I2S, GMAC, I2C, CEC, CLCD, ARM trace, MiPHY debug, PCIe, and SATA routing.
- Each pin function is described with the SPEAr pinctrl structures: `struct spear_muxreg`, `struct spear_modemux`, `struct spear_pingroup`, and `struct spear_function`.
- `spear1340_pingroups` and `spear1340_functions` aggregate all groups and functions for registration.
- `gpio_request_endisable(struct spear_pmx *pmx, int pin, bool enable)` is the file's only local behavior beyond platform registration. It adjusts the first-level function-enable bit when a pin is requested or released as GPIO.
- `spear1340_machdata` supplies pins, groups, functions, the GPIO request callback, and `.modes_supported = false`.

## Control Flow

All mux data is statically initialized. `arch_initcall(spear1340_pinctrl_init)` registers `spear1340_pinctrl_driver`. A matching platform device invokes `spear1340_pinctrl_probe`, which calls `spear_pinctrl_probe(pdev, &spear1340_machdata)`.

At runtime, the generic SPEAr pinctrl core uses `spear1340_machdata` to expose groups and functions. When GPIO request/release needs direct pad-level switching, the generic core can call `gpio_request_endisable`. That helper increments the pin index because GPIO configuration starts from bit 1 of the base function-enable register, derives a 32-bit register index and bit offset, selects the correct register range (`PAD_FUNCTION_EN_1`..`4` or `PAD_FUNCTION_EN_5`..`8`), then clears the bit for GPIO enable or sets it for peripheral mode.

## Dependencies

The file depends on Linux init, error, module device-table, and platform-device headers, and on the shared SPEAr pinctrl definitions from `pinctrl-spear.h`. Visible external APIs include `spear_pinctrl_probe`, `pmx_readl`, `pmx_writel`, the SPEAr pinctrl data structures, `SPEAR_PIN_*`, `PINCTRL_PIN`, and platform-driver registration.

The generic implementation and macro definitions are not researched here; their behavior is inferred only from this file's use.

## Integration Points

- Device-tree binding: `st,spear1340-pinmux`.
- Generic pinctrl integration: `spear_pinctrl_probe` consumes `spear1340_machdata`.
- GPIO integration: `.gpio_request_endisable = gpio_request_endisable` is a SPEAr1340-specific hook for switching pad ownership between GPIO and peripheral.
- Peripheral integration is expressed through named functions and groups for FSMC, keyboard, audio, video input/cameras, SMI, SSP, UART, I2S, Ethernet, I2C, CEC, storage-card modes, CLCD, trace/debug, PCIe, and SATA.
- The two-level muxing model means board pinctrl state must select both the GPIO/peripheral level and, when required, primary/alternate peripheral bits.

## Risks

- `gpio_request_endisable` computes register offsets with `sizeof(int *)`, which depends on pointer size rather than a fixed 4-byte register stride. If compiled for an ABI where pointer size is not 4, the register offset calculation would be suspicious. The source likely assumes the target architecture/register spacing matches the expression.
- Two-level muxing increases the chance that a group appears enabled at one level but still routes to an unintended alternate peripheral at the second level.
- Dense mask/value macros are hand-maintained and easy to desynchronize from the hardware reference manual.
- Many functions share pads, especially VIP/camera, GMAC variants, CLCD, and storage-card modes. Incorrect board states may request incompatible combinations.
- No file-local validation checks whether a function's pin list and muxreg masks are consistent.

## Test/Build Signals

- Build tests should compile the SPEAr1340 object and catch type or symbol mismatches in `gpio_request_endisable`, `spear1340_machdata`, and all static table references.
- Boot testing should confirm a `st,spear1340-pinmux` node probes and registers all functions.
- GPIO request/release testing is important because this file has SoC-specific GPIO switching behavior.
- Board tests should include at least one first-level-only function, one primary/alternate shared peripheral, and one GPIO transition.
- Pinctrl debug output should show pins 0-251 and the expected SPEAr1340 groups/functions.
