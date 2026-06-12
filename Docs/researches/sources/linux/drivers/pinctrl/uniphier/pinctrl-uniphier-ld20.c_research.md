# Research: sources/linux/drivers/pinctrl/uniphier/pinctrl-uniphier-ld20.c

## Purpose

This file provides the UniPhier LD20 SoC-specific pinctrl data and platform driver. It describes LD20 pins, mux groups, functions, GPIO ranges, and GPIO mux policy, then delegates all runtime behavior to the shared UniPhier pinctrl core.

## Important APIs/data structures

- `uniphier_ld20_pins[]` defines LD20 pin descriptors with input-enable, drive-strength, and pull metadata. LD20 uses many 3-bit drive-strength controls, with eMMC pins using 2-bit drive controls and fixed drive entries for some dedicated pins.
- Functional group arrays cover audio input/output variants, eMMC, RGMII/RMII Ethernet, high-speed converter channels, I2C, NAND, SD, SPI, system bus, UART, and USB.
- `gpio_range0_pins[]`, `gpio_range1_pins[]`, and `gpio_range2_pins[]` describe GPIO-capable pins, including PORT and XIRQ aliases.
- `uniphier_ld20_groups[]` registers functional groups plus three GPIO range groups.
- `uniphier_ld20_functions[]` maps exported functions to allowed groups.
- `uniphier_ld20_pindata` enables `UNIPHIER_PINCTRL_CAPS_PERPIN_IECTRL` and points the core at `uniphier_ld20_get_gpio_muxval()`.

## Control flow

The platform driver binds `socionext,uniphier-ld20-pinctrl`, calls `uniphier_ld20_pinctrl_probe()`, and passes `uniphier_ld20_pindata` to the common probe. The common core validates the tables, registers pinctrl operations, and later applies selected LD20 group mux values to the pinmux registers.

GPIO muxing follows the LD20 callback: GPIO offsets 132 and 135 return mux value `13`, offsets 120 through 143 return mux value `14`, and all other GPIO offsets return mux value `15`. Function selection itself is table-driven from `uniphier_ld20_groups[]` and the per-group mux value arrays.

## Dependencies

The file depends on `pinctrl-uniphier.h` for UniPhier macros and SoC data structures, Linux platform/OF registration headers, and shared core symbols `uniphier_pinctrl_probe()` and `uniphier_pinctrl_pm_ops`. Runtime register access, pinconf, pinmux, and PM behavior are all provided by `pinctrl-uniphier-core.c`.

## Integration points

The device tree compatible string is `socionext,uniphier-ld20-pinctrl`. Exposed functions include `ain1`, `ain2`, `ain3`, `aout1`, `aout2`, `aout3`, `aout4`, `aoutiec1`, `aoutiec2`, `emmc`, `ether_rgmii`, `ether_rmii`, `hscin0` through `hscin4`, `hscout0`, `hscout1`, `i2c0`, `i2c1`, `i2c3`, `i2c4`, `nand`, `sd`, `spi0` through `spi3`, `system_bus`, `uart0` through `uart3`, and `usb0` through `usb3`. GPIO integration is provided by the three GPIO range groups and the core's `gpio_request_enable` hook.

## Risks

The LD20 file contains a large number of alternate audio and high-speed converter groups, which increases the chance of pin/mux-array length mismatches. The SD group intentionally omits `SDVOLC`, so consumers must not assume the group is identical to other UniPhier variants. Because LD20 uses per-pin input enable and many 3-bit drive controls, incorrect descriptor control indexes can affect both pin configuration and PM register save sizing. GPIO XIRQ aliases require the callback's offset mapping to stay aligned with the GPIO range arrays.

## Test/build signals

Build signal is successful compilation and linkage of the LD20 built-in platform driver with the core. Runtime signals include successful probe for `socionext,uniphier-ld20-pinctrl`, correct DT pin state resolution for LD20 functions, GPIO requests applying mux values 13/14/15 according to offset, valid drive-strength/bias configuration through generic pinconf, and clean suspend/resume restore of mux, drive, pull, and input-enable registers.
