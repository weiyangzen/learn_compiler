# Research: sources/linux/drivers/pinctrl/uniphier/pinctrl-uniphier-pxs2.c

## Purpose
This file supplies the UniPhier PXS2 pinctrl database and platform-driver wrapper. It maps PXS2 package pins to pin control attributes, mux groups, pinmux functions, GPIO ranges, and a small GPIO-specific mux policy consumed by the shared UniPhier pinctrl core.

## Important APIs/Data Structures
`uniphier_pxs2_pins` lists pin descriptors built with `UNIPHIER_PINCTRL_PIN`; several pins use fixed drive settings such as `UNIPHIER_PIN_DRV_FIXED8`, while SD pins use 2-bit drive fields and fixed pull-up attributes. The file defines named pin arrays and mux-value arrays for audio input/output, eMMC, Ethernet MII/RGMII/RMII, I2C, NAND, SD, SPI, system bus, UART, and USB variants. `gpio_range0_pins` and `gpio_range1_pins` feed GPIO-oriented groups. `uniphier_pxs2_pindata` collects all tables into `struct uniphier_pinctrl_socdata`.

## Control Flow
At boot, `builtin_platform_driver` registers the platform driver. A device-tree node with compatible `socionext,uniphier-pxs2-pinctrl` calls `uniphier_pxs2_pinctrl_probe()`, which invokes `uniphier_pinctrl_probe()`. During GPIO requests, `uniphier_pxs2_get_gpio_muxval()` returns mux value `14` for GPIO offsets `120..143` covering XIRQ aliases, otherwise `15`.

## Dependencies
The file depends on generic Linux platform-device, OF, and pinctrl APIs and on local declarations from `pinctrl-uniphier.h`. The shared UniPhier core owns actual register access, pinctrl registration, pinmux operation dispatch, and suspend/resume behavior.

## Integration Points
The table is integrated through `uniphier_pxs2_pindata`. Its `.caps = 0` means no extra Pro5/PXS3-specific capability flags are requested. Function names and group names form the DT-facing mux vocabulary that board files use in pinctrl states.

## Risks
The data arrays encode hardware contracts by position. Incorrect mux values or pin membership can silently route peripherals to wrong pads. GPIO/XIRQ alias handling is special-cased by offset range and should stay aligned with the GPIO numbering used by the common driver and DT bindings.

## Test/Build Signals
Build checks include the `BUILD_BUG_ON_ZERO` length validation inside `UNIPHIER_PINCTRL_GROUP` and successful compilation of the platform driver. Runtime signals include successful matching of the PXS2 compatible string, pinctrl registration, and peripheral tests that exercise Ethernet, storage, UART, USB, and GPIO/XIRQ mux paths.
