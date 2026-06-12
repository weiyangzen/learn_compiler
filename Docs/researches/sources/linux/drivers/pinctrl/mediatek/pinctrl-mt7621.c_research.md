# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt7621.c

## Purpose

This file describes MT7621 pin multiplexing for the MTMIPS pinctrl implementation. It maps MT7621 mode-register fields to named pin groups and alternate functions for common router SoC peripherals such as UART, I2C, JTAG, WDT, PCIe, MDIO, RGMII, SPI, SDHCI, NAND, PCM, I2S, and SPDIF.

## Important APIs/Data Structures

- `MT7621_GPIO_MODE_*` constants define mux bit positions, masks, and GPIO fallback values for multi-bit groups including UART2/3, WDT, PCIe, MDIO, SPI, and SDHCI.
- `struct mtmips_pmx_func` arrays define group-local alternate functions: `uart1_grp`, `i2c_grp`, `uart3_grp`, `uart2_grp`, `jtag_grp`, `wdt_grp`, `pcie_rst_grp`, `mdio_grp`, `rgmii2_grp`, `spi_grp`, `sdhci_grp`, and `rgmii1_grp`.
- `FUNC()` entries encode function name, mux value, first GPIO number, and pin count.
- `mt7621_pinmux_data[]` is the SoC group table. It combines `GRP()` for simple selectors and `GRP_G()` for groups with masks, GPIO fallback values, and shifts.
- `mt7621_pinctrl_probe()` delegates setup to `mtmips_pinctrl_init(pdev, mt7621_pinmux_data)`.
- `mt7621_pinctrl_match[]` supports `ralink,mt7621-pinctrl` and the fallback `ralink,rt2880-pinmux`.

## Control Flow

`core_initcall_sync(mt7621_pinctrl_init)` registers the MT7621 platform driver. On OF match, the probe function passes `mt7621_pinmux_data[]` to the shared MTMIPS pinctrl initializer. The MTMIPS core registers the groups/functions and programs the SoC mode register when pinctrl clients select a function.

## Dependencies

The file includes `<linux/module.h>`, `<linux/platform_device.h>`, `<linux/of.h>`, and `pinctrl-mtmips.h`. It relies on MTMIPS pinmux macros and initialization helpers rather than the newer Paris pinctrl structures.

## Integration Points

The device-tree compatible strings are `ralink,mt7621-pinctrl` and `ralink,rt2880-pinmux`, exported with `MODULE_DEVICE_TABLE`. Board pinctrl states refer to group/function names such as `uart1`, `i2c`, `uart3`, `uart2`, `jtag`, `wdt`, `pcie`, `mdio`, `rgmii2`, `spi`, `sdhci`, and `rgmii1`. Alternate function names inside groups include `i2s`, `pcm`, `spdif2`, `spdif3`, `nand1`, and `nand2`.

## Risks

MT7621 has several packed two-bit mux fields, so incorrect masks, shifts, or GPIO fallback values can break a whole peripheral group or prevent returning pins to GPIO mode. SPI and SDHCI share alternate NAND modes, so board DTS selections must match actual board wiring. The fallback `ralink,rt2880-pinmux` compatible can broaden the binding surface beyond MT7621-specific systems. Function names with spaces, such as `wdt rst`, `wdt refclk`, `pcie rst`, and `pcie refclk`, require exact matching by pinctrl consumers.

## Test/Build Signals

Build signals include successful compilation against `pinctrl-mtmips` and OF match table generation. Runtime signals include successful probe, visible groups/functions in pinctrl debug output, correct mode-register programming for simple and `GRP_G` groups, and board-level validation for UARTs, I2C, JTAG, WDT, PCIe, MDIO/RGMII, SPI/NAND, SDHCI/NAND, and GPIO fallback modes.
