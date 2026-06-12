# Research: sources/linux/drivers/pinctrl/uniphier/pinctrl-uniphier-ld11.c

## Purpose

This file provides the UniPhier LD11 SoC-specific pinctrl description. It defines LD11 pin descriptors, mux groups, pinmux functions, GPIO-capable pin ranges, the GPIO mux-value policy, and the platform driver that binds `socionext,uniphier-ld11-pinctrl` to the shared UniPhier core.

## Important APIs/data structures

- `uniphier_ld11_pins[]` is the LD11 `struct pinctrl_pin_desc` table. Entries encode pin number, name, input-enable control availability, drive control type/index, and pull direction/index through UniPhier macros.
- Per-function `*_pins[]` and `*_muxvals[]` arrays describe muxable groups such as audio input/output, eMMC, RMII Ethernet, high-speed converter input/output, I2C, NAND, SPI, system bus, UART, and USB.
- `gpio_range0_pins[]` through `gpio_range5_pins[]` list discontinuous GPIO/XIRQ-capable pins exposed as GPIO groups.
- `uniphier_ld11_groups[]` combines functional groups and GPIO range groups using `UNIPHIER_PINCTRL_GROUP()` and `UNIPHIER_PINCTRL_GROUP_GPIO()`.
- `uniphier_ld11_functions[]` maps public pinmux function names to their allowed group-name arrays.
- `uniphier_ld11_pindata` supplies the core with pins, groups, functions, GPIO mux callback, and `UNIPHIER_PINCTRL_CAPS_PERPIN_IECTRL`.

## Control flow

The built-in platform driver matches the LD11 compatible string and calls `uniphier_ld11_pinctrl_probe()`. That probe delegates to `uniphier_pinctrl_probe()` with `uniphier_ld11_pindata`. After registration, the common core serves pinctrl group/function enumeration from the LD11 tables and programs mux values from the chosen group arrays.

GPIO requests call `uniphier_ld11_get_gpio_muxval()`. LD11 returns mux value `13` for GPIO offsets 132 and 135, mux value `14` for GPIO offsets 120 through 143, and mux value `15` otherwise. This special-cases selected XIRQ lines while leaving most GPIO requests on the default GPIO mux value.

## Dependencies

This file depends on the shared UniPhier pinctrl definitions and macros from `pinctrl-uniphier.h`, Linux platform driver and OF match support, and the core functions `uniphier_pinctrl_probe()` and `uniphier_pinctrl_pm_ops`. It uses the common driver's interpretation of UniPhier pin descriptor `drv_data`, group tables, function tables, and GPIO mux callback.

## Integration points

Device tree nodes with compatible `socionext,uniphier-ld11-pinctrl` bind to this driver. Pin state consumers can request functions including `ain1`, `aout1`, `ainiec1`, `aoutiec1`, `aoutiec2`, `emmc`, `ether_rmii`, `hscin0`, `hscin1`, `hscin2`, `hscout0`, `hscout1`, `i2c0`, `i2c1`, `i2c3`, `i2c4`, `nand`, `spi0`, `spi1`, `system_bus`, `uart0`, `uart1`, `uart2`, `uart3`, `usb0`, `usb1`, and `usb2`. GPIO integration is through the six GPIO range groups that the core exposes to the pinctrl GPIO request path.

## Risks

LD11 has many sparse pin numbers and multiple GPIO ranges, so range-to-offset mistakes would select the wrong GPIO mux value. The SoC declares per-pin input enable; incorrect pin descriptor input-enable data would directly affect the core's IECTRL programming. Several groups share pins with alternate mux values, so mismatched `*_pins[]` and `*_muxvals[]` arrays would cause incorrect peripheral routing. Dedicated/fixed-drive pins use `-1` control indexes and fixed drive types; treating those as writable controls would be invalid.

## Test/build signals

Build signal is successful compilation of this built-in platform driver with the shared UniPhier core. Runtime signals include a successful probe for `socionext,uniphier-ld11-pinctrl`, usable pinctrl states for the listed functions, GPIO requests on PORT and XIRQ ranges selecting mux values 13/14/15 as expected, and suspend/resume preserving LD11 pinctrl state through `uniphier_pinctrl_pm_ops`.
