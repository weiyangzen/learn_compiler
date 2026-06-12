# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-rt305x.c

## Purpose

This file provides RT305x-family mux data and platform-driver glue for the mtmips pinctrl common driver. It supports RT305x/RT3350, RT3352, and RT5350 variants by selecting one of several group tables at probe time based on SoC detection helpers.

## Important APIs/Data Structures

- `RT305X_GPIO_MODE_*`, `RT5350_GPIO_MODE_*`, and `RT3352_GPIO_MODE_*`: mux bit positions, masks, and values.
- Shared function arrays: `i2c_grp`, `spi_grp`, `uartf_grp`, `uartlite_grp`, `jtag_grp`, `mdio_grp`, and SoC-specific LED/RGMII/LNA/PA/SPI-CS groups.
- `rt3050_pinmux_data[]`, `rt3352_pinmux_data[]`, `rt5350_pinmux_data[]`: sentinel-terminated `mtmips_pmx_group` tables.
- `rt305x_pinctrl_probe()`: selects the correct table using `soc_is_rt5350()`, `soc_is_rt305x()`, `soc_is_rt3350()`, and `soc_is_rt3352()`.
- `rt305x_pinctrl_match[]`: OF match table for RT305x, RT3352, RT5350, and a legacy RT2880 pinmux compatible.

## Control Flow

The driver registers at core init. Probe branches on the detected SoC variant and calls `mtmips_pinctrl_init()` with the matching table. The common driver then indexes all groups/functions. Mux selection later writes the shared GPIO mode register using each group's mask/shift and selected function value; the UARTF group uses a multi-bit field with multiple function values.

## Dependencies

- Linux module, platform-device, and OF APIs.
- Ralink headers `ralink_regs.h` and `rt305x.h` for SoC detection.
- `pinctrl-mtmips.h` and the common mtmips implementation.

## Integration Points

- Device tree compatibles choose the platform driver; runtime SoC helpers choose the exact mux table.
- Function names such as `"uartf"`, `"pcm uartf"`, `"gpio i2s"`, `"spi_cs1"`, and `"wdg_cs1"` are exposed to pinctrl consumers.
- Shared groups reuse function arrays across SoC variants while variant tables adjust pin ranges and available groups.

## Risks

- The OF table includes `"ralink,rt2880-pinmux"` even though the data path is RT305x-family-specific, which can be confusing in mixed-platform configurations.
- SoC detection controls table selection; a wrong `soc_is_*` result leads to valid-looking but incorrect mux programming.
- Multi-bit UARTF and SPI-CS fields require exact masks and values.
- Some groups overlap pins with different functions across variants, so DTS reuse between RT305x, RT3352, and RT5350 is risky.

## Test/Build Signals

- Build for Ralink/mtmips platforms with this driver and `pinctrl-mtmips.c`.
- Probe each supported SoC variant and confirm the expected group set appears in pinctrl debug output.
- DTS tests should cover UARTF multi-function modes, SPI CS1 alternate watchdog mode, and variant-only LED/RGMII/LNA/PA groups.
