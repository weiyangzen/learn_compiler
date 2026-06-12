# Research: sources/linux/drivers/gpu/drm/panel/panel-newvision-nv3052c.c

## Purpose
This file implements a SPI/MIPI-DBI DRM panel driver for NewVision NV3052C IPS LCD panels. It supports several DPI panels by combining panel-specific register tables with common controller initialization.

## Important APIs/data structures
`struct nv3052c_reg` stores command/value pairs. `struct nv3052c_panel_info` holds modes, size, bus format/flags, and the panel-specific register script. `struct nv3052c` embeds the DRM panel and DBI handle plus supply/reset resources. `common_init_regs[]` contains shared gamma, GIP timing, pad mapping, and page-selection registers.

## Control flow
`nv3052c_probe()` allocates a DPI panel, selects match data, gets the `"power"` regulator and reset GPIO, initializes DBI over SPI, disables DBI reads, attaches optional backlight, and adds the panel. `prepare()` enables power, resets the chip, writes panel-specific registers, writes common registers, and exits sleep. `enable()` sends display-on and waits 120 ms if a backlight exists. `disable()` sends display-off. `unprepare()` enters sleep, asserts reset, and disables power. `get_modes()` publishes all descriptor modes and display bus details.

## Dependencies
The driver depends on SPI, MIPI DBI, DRM panel/mode APIs, media bus formats, regulator/GPIO APIs, and optional DT backlight.

## Integration points
It binds to `leadtek,ltk035c5444t`, `fascontek,fs035vg158`, and `anbernic,rg35xx-plus-panel`, with matching SPI IDs. It exposes `DRM_MODE_CONNECTOR_DPI` because pixel data is parallel RGB while SPI only controls registers.

## Risks
Register tables are mostly undocumented and use page switching; a single value can affect gamma, VCOM, or pad mapping. The source contains a malformed author string missing a closing parenthesis, which is harmless for C parsing but visible metadata. `prepare()` disables the regulator on write failures but does not restore reset state beyond the current values.

## Test/build signals
Signals include DBI SPI init, correct compatible-to-info selection, register writes completing, all expected modes exposed, RGB888 bus format and flags reported, display-on/backlight timing, and remove calling disable/unprepare cleanly.
