# Research: sources/linux/drivers/pinctrl/uniphier/pinctrl-uniphier-pro4.c

## Purpose

This file defines the UniPhier Pro4 pinctrl SoC data and platform driver. It supplies a large Pro4 pin descriptor table, mux groups, GPIO range data, function mappings, GPIO mux policy, and the Pro4 device tree compatible string to the shared UniPhier core.

## Important APIs/data structures

- `uniphier_pro4_pins[]` is the Pro4 pin descriptor table, including input-enable, drive-strength, and pull metadata for a wide pin-number range.
- Per-group arrays define eMMC, MII/RGMII/RMII Ethernet including an alternate RMII group, I2C, NAND, SD and SD1, SPI, system bus chip-select variants, UART, and USB groups.
- `gpio_range_pins[]` defines the Pro4 GPIO-capable pin set.
- `uniphier_pro4_groups[]` registers all functional groups and the GPIO range group.
- `uniphier_pro4_functions[]` exposes the public function list.
- `uniphier_pro4_pindata` sets `UNIPHIER_PINCTRL_CAPS_DBGMUX_SEPARATE`, causing the shared core to use the separate debug-mux register packing and load-register behavior.

## Control flow

The Pro4 platform driver matches `socionext,uniphier-pro4-pinctrl`, calls `uniphier_pro4_pinctrl_probe()`, and delegates to `uniphier_pinctrl_probe()` with Pro4 data. The common core registers the pinctrl device, serves function/group queries from Pro4 arrays, and writes mux values for selected groups.

GPIO requests call `uniphier_pro4_get_gpio_muxval()`. GPIO offsets 134 through 140, corresponding to XIRQ14-20, return mux value `2`; all other GPIO offsets return mux value `7`. Because Pro4 advertises separate debug mux capability, mux writes use 4-bit normal/debug fields and trigger `UNIPHIER_PINCTRL_LOAD_PINMUX` after programming.

## Dependencies

This file depends on `pinctrl-uniphier.h`, Linux platform/OF support, and shared core symbols `uniphier_pinctrl_probe()` and `uniphier_pinctrl_pm_ops`. It relies on the core's special handling for `UNIPHIER_PINCTRL_CAPS_DBGMUX_SEPARATE` during normal mux writes and resume.

## Integration points

Device tree binding is `socionext,uniphier-pro4-pinctrl`. Exposed functions are `emmc`, `ether_mii`, `ether_rgmii`, `ether_rmii`, `i2c0`, `i2c1`, `i2c2`, `i2c3`, `i2c6`, `nand`, `sd`, `sd1`, `spi0`, `spi1`, `system_bus`, `uart0`, `uart1`, `uart2`, `uart3`, and `usb0` through `usb3`. GPIO integration is through one GPIO range group and the Pro4-specific mux callback.

## Risks

The Pro4 file uses a different capability mode from most listed SoCs: incorrect handling of `UNIPHIER_PINCTRL_CAPS_DBGMUX_SEPARATE` would write the wrong mux fields or fail to latch them. The GPIO mux values are Pro4-specific, using 2 and 7 instead of the 14/15 pattern used by several other UniPhier variants. The system bus exposes many chip selects and mux alternatives, increasing risk of off-by-one or group-name mismatches. The large pin table and high pin numbers make PM register region sizing dependent on accurate descriptor metadata.

## Test/build signals

Build signal is successful compilation of the Pro4 built-in platform driver with the common core. Runtime signals include successful probe for `socionext,uniphier-pro4-pinctrl`, function/group resolution for Pro4 DT pin states, GPIO requests selecting mux value 2 for XIRQ14-20 and 7 otherwise, mux changes taking effect after the load-register write, and suspend/resume restoring registers and reloading pinmux in debug-mux-separate mode.
