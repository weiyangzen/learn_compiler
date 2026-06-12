# Research: sources/linux/drivers/pinctrl/uniphier/pinctrl-uniphier-nx1.c

## Purpose

This file provides the UniPhier NX1 pinctrl SoC data and platform driver. It is a compact SoC table for NX1 pins, mux groups, GPIO ranges, functions, GPIO mux policy, and the `socionext,uniphier-nx1-pinctrl` binding.

## Important APIs/data structures

- `uniphier_nx1_pins[]` defines NX1 pin descriptors with input-enable, drive-strength, and pull metadata.
- Functional pin/mux arrays cover eMMC, RGMII/RMII Ethernet, I2C0-6, SD, SPI0-1, UART0-3 with CTS/RTS or modem variants, and USB0-1.
- `gpio_range0_pins[]` through `gpio_range4_pins[]` define five GPIO range groups.
- `uniphier_nx1_groups[]` registers functional groups and GPIO ranges.
- `uniphier_nx1_functions[]` maps NX1 function names to their group arrays.
- `uniphier_nx1_pindata` enables `UNIPHIER_PINCTRL_CAPS_PERPIN_IECTRL` and points to `uniphier_nx1_get_gpio_muxval()`.

## Control flow

The built-in platform driver matches `socionext,uniphier-nx1-pinctrl`, calls `uniphier_nx1_pinctrl_probe()`, and passes NX1 SoC data to the shared core. The common core then provides all pinctrl operations by reading NX1 pins, groups, functions, GPIO callback, and capability flags.

GPIO request muxing is simple on NX1: `uniphier_nx1_get_gpio_muxval()` returns mux value `14` for GPIO offsets greater than or equal to 120, covering XIRQ lines, and mux value `15` for all lower offsets.

## Dependencies

This file depends on `pinctrl-uniphier.h`, Linux OF/platform support, and the shared UniPhier core. The core interprets NX1 tables for pinmux register writes, input-enable control, drive-strength control, pull control, and suspend/resume state preservation.

## Integration points

Device tree nodes bind through compatible `socionext,uniphier-nx1-pinctrl`. Exposed functions are `emmc`, `ether_rgmii`, `ether_rmii`, `i2c0`, `i2c1`, `i2c2`, `i2c3`, `i2c4`, `i2c5`, `i2c6`, `sd`, `spi0`, `spi1`, `uart0`, `uart1`, `uart2`, `uart3`, `usb0`, and `usb1`. GPIO integration uses five GPIO range groups and the core GPIO request path.

## Risks

Some NX1 groups use `-1` mux values for dedicated eMMC pins, which relies on the core's dedicated-pin skip behavior. The SoC enables per-pin input control, so pin numbers and IECTRL metadata must align with hardware. GPIO range fragmentation increases the risk of offset mismatch, particularly around the callback's `gpio_offset >= 120` XIRQ rule. NX1 has many I2C instances with similar two-pin groups, so table name and mux-value mixups are plausible.

## Test/build signals

Build signal is successful compilation and linkage of the NX1 built-in platform driver. Runtime signals include successful probe for `socionext,uniphier-nx1-pinctrl`, visible NX1 groups/functions in pinctrl, GPIO request mux values 14 for XIRQ offsets and 15 otherwise, working generic pinconf for bias/drive/input-enable, and PM sleep restore through `uniphier_pinctrl_pm_ops`.
