# Research: sources/linux/drivers/pinctrl/uniphier/pinctrl-uniphier-ld4.c

## Purpose

This file contains the UniPhier LD4 pinctrl SoC description and platform driver. It declares LD4 pins, peripheral mux groups, GPIO range data, supported pinmux functions, GPIO mux-value rules, and the LD4 binding to the shared UniPhier pinctrl core.

## Important APIs/data structures

- `uniphier_ld4_pins[]` is the LD4 pin descriptor table, encoding pin names, input-enable metadata, drive control type/index, and pull metadata.
- Per-group pin and mux arrays define LD4 functions for eMMC, MII/RMII Ethernet, I2C0-3, NAND with optional CS1, SD, SPI0, system bus with chip selects, UART variants, and USB variants.
- `gpio_range_pins[]` defines the single LD4 GPIO group spanning GPIO-capable PORT and XIRQ pins.
- `uniphier_ld4_groups[]` registers functional groups and the GPIO range group.
- `uniphier_ld4_functions[]` exposes public function names to the pinmux core.
- `uniphier_ld4_pindata` uses `.caps = 0`, so the common core uses shared input-enable semantics and the non-separated debug mux register layout.

## Control flow

The built-in platform driver matches `socionext,uniphier-ld4-pinctrl`, calls `uniphier_ld4_pinctrl_probe()`, and delegates registration to `uniphier_pinctrl_probe()`. Once registered, pinctrl function selection uses the LD4 group arrays; the common core iterates each group's pins and writes each corresponding mux value.

GPIO requests are routed through `uniphier_ld4_get_gpio_muxval()`. Offsets 0 through 22, 121 through 131, and 134 return mux value `0`; offsets 120, 132, and 135 return mux value `14`; all other offsets return mux value `15`.

## Dependencies

The file depends on the shared UniPhier header macros and data structures, Linux platform driver and OF matching APIs, and core symbols `uniphier_pinctrl_probe()` and `uniphier_pinctrl_pm_ops`. It relies on the core for all register access, generic pin configuration, pinmux programming, GPIO request handling, and PM state save/restore.

## Integration points

Device tree integration uses compatible `socionext,uniphier-ld4-pinctrl`. Exposed functions are `emmc`, `ether_mii`, `ether_rmii`, `i2c0`, `i2c1`, `i2c2`, `i2c3`, `nand`, `sd`, `spi0`, `system_bus`, `uart0`, `uart1`, `uart2`, `uart3`, `usb0`, `usb1`, and `usb2`. GPIO integration is through the single GPIO range group and the LD4-specific GPIO mux callback.

## Risks

LD4 uses `.caps = 0`, so the common core will reject per-pin input disabling when input-enable controls are shared. Several mux values are high-numbered alternates such as UART and USB variants, so accidental reuse of another SoC's mux table would route peripherals incorrectly. Some system bus mux values are `-1`, meaning dedicated pins that the core intentionally skips. The GPIO callback has several exception ranges; GPIO offset calculation must match `gpio_range_pins[]`.

## Test/build signals

Build signal is successful compilation of the LD4 built-in platform driver. Runtime signals include successful probe for `socionext,uniphier-ld4-pinctrl`, correct function/group visibility in pinctrl, working GPIO requests across the single GPIO range with mux values 0/14/15, and PM sleep restore through the common UniPhier PM ops.
