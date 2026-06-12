# Research: sources/linux/drivers/pinctrl/uniphier/pinctrl-uniphier-ld6b.c

## Purpose

This file defines the UniPhier LD6b SoC pinctrl data and platform driver. It supplies the shared core with LD6b pin descriptors, peripheral mux groups, GPIO range groups, supported functions, GPIO mux-value logic, and the device tree compatible binding.

## Important APIs/data structures

- `uniphier_ld6b_pins[]` describes LD6b pins and encodes drive, pull, and input-enable metadata.
- Per-group arrays define muxable hardware blocks including `adinter` for Achip-Dchip interconnect, eMMC, RGMII/RMII Ethernet, I2C, NAND, SD, SPI, system bus chip-select variants, UART variants, and USB0-3.
- `gpio_range0_pins[]` and `gpio_range1_pins[]` define two GPIO range groups.
- `uniphier_ld6b_groups[]` registers functional groups and both GPIO ranges.
- `uniphier_ld6b_functions[]` exposes LD6b pinmux functions to pinctrl clients.
- `uniphier_ld6b_pindata` uses `.caps = 0` and points to `uniphier_ld6b_get_gpio_muxval()`.

## Control flow

The platform driver matches `socionext,uniphier-ld6b-pinctrl`, invokes `uniphier_ld6b_pinctrl_probe()`, and delegates to the common `uniphier_pinctrl_probe()` with LD6b data. The core uses the LD6b tables for group enumeration, function-to-group mapping, pin mux programming, pin configuration, and PM region sizing.

GPIO request muxing calls `uniphier_ld6b_get_gpio_muxval()`. GPIO offsets 120 through 143, representing XIRQ aliases, return mux value `14`; every other GPIO offset returns mux value `15`.

## Dependencies

The file depends on UniPhier macro definitions and structs in `pinctrl-uniphier.h`, Linux platform/OF support, and the shared core's probe and PM ops. It does not program registers directly; all register writes are performed by the core based on this file's tables.

## Integration points

Device tree compatible string is `socionext,uniphier-ld6b-pinctrl`. Exposed functions include `adinter`, `emmc`, `ether_rgmii`, `ether_rmii`, `i2c0`, `i2c1`, `i2c2`, `i2c3`, `nand`, `sd`, `spi0`, `spi1`, `system_bus`, `uart0`, `uart1`, `uart2`, and `usb0` through `usb3`. GPIO integration is through two GPIO range groups, with XIRQ aliases handled specially by the callback.

## Risks

The `adinter` group is LD6b-specific and has a long mux array, so pin-count alignment is important. With `.caps = 0`, shared input-enable semantics apply, and per-pin input disable is not available. The GPIO callback comment notes that XIRQ0-23 are aliases of PORT150-177; if the GPIO range data changes without updating this policy, GPIO mode selection may be wrong. Many groups use reused peripheral names from other UniPhier variants but different mux values, so cross-SoC copy errors are a risk.

## Test/build signals

Build signal is successful compilation of the LD6b built-in platform driver. Runtime signals include successful probe for `socionext,uniphier-ld6b-pinctrl`, correct pinctrl function/group enumeration, GPIO requests selecting mux value 14 for XIRQ offsets and 15 otherwise, generic pinconf operations behaving according to encoded pin metadata, and suspend/resume restoring LD6b register state through the core.
