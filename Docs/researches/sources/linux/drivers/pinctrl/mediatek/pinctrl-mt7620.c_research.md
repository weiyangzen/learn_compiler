# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt7620.c

## Purpose

This file implements the MT7620/RT2880-style pinmux description for the older `pinctrl-mtmips` driver path. It does not use the Paris pinctrl data model; instead, it describes mux groups, alternate functions, GPIO fallback values, and mode-register bit positions for MT7620A-class MIPS networking SoCs.

## Important APIs/Data Structures

- `MT7620_GPIO_MODE_*` constants define mux values, masks, and shifts for shared mode-register fields such as UART0, NAND/SD, PCIe, WDT, and MDIO.
- `struct mtmips_pmx_func` arrays describe alternate functions and the GPIO pin ranges they occupy. Examples include `i2c_grp`, `spi_grp`, `uartlite_grp`, `mdio_grp`, `uartf_grp`, `wdt_grp`, `pcie_rst_grp`, and `nd_sd_grp`.
- `FUNC()` entries provide function name, mux value, first GPIO number, and pin count for each selectable function.
- `mt7620a_pinmux_data[]` is the main `struct mtmips_pmx_group` table. It uses `GRP()` for simple one-bit mode selectors and `GRP_G()` where a group has a multi-bit mask, explicit GPIO value, and shift.
- `mt7620_pinctrl_probe()` calls `mtmips_pinctrl_init(pdev, mt7620a_pinmux_data)`.
- `mt7620_pinctrl_match[]` supports both `ralink,mt7620-pinctrl` and `ralink,rt2880-pinmux`.

## Control Flow

`core_initcall_sync(mt7620_pinctrl_init)` registers the platform driver. When a compatible platform device appears, `mt7620_pinctrl_probe()` delegates all setup to `mtmips_pinctrl_init`. The shared MTMIPS code interprets `mt7620a_pinmux_data[]`, exposes the listed groups/functions to the Linux pinctrl subsystem, and programs the SoC mode register according to the selected group function.

## Dependencies

The file includes Linux module, platform-device, and OF headers plus `pinctrl-mtmips.h`. It depends on the MTMIPS-specific macros and initialization function: `FUNC`, `GRP`, `GRP_G`, `struct mtmips_pmx_func`, `struct mtmips_pmx_group`, and `mtmips_pinctrl_init`.

## Integration Points

The device-tree compatible strings are `ralink,mt7620-pinctrl` and `ralink,rt2880-pinmux`, exported through `MODULE_DEVICE_TABLE`. Board DTS pinctrl nodes reference group/function names such as `i2c`, `uartf`, `spi`, `uartlite`, `wdt`, `mdio`, `rgmii1`, `spi refclk`, `pcie`, `nd_sd`, `rgmii2`, `wled`, `ephy`, and `pa`. The group table terminates with `{ 0 }`, which the common MTMIPS parser relies on.

## Risks

Several groups share packed mode-register fields, so mask/shift/value mistakes can affect unrelated functions. `uartf_grp` has many alternate mux values and partial GPIO fallback ranges, making it the most error-prone table. Some function names include spaces, such as `spi refclk`, `wdt rst`, and `pcie refclk`; device-tree users must match the names expected by the common driver. The legacy fallback compatible `ralink,rt2880-pinmux` may bind this data to boards that expect older behavior.

## Test/Build Signals

Build signals include successful compilation with `pinctrl-mtmips` and OF modalias generation. Runtime signals include successful `mt7620-pinctrl` probe, visible pinctrl groups/functions, correct selection of simple groups and `GRP_G` multi-bit groups, and board-level smoke tests for UART, SPI, MDIO/RGMII, PCIe reset/reference clock, NAND/SD, WDT, and GPIO fallback modes.
