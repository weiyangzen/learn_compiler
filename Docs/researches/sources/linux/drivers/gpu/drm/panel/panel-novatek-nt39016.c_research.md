# Research: sources/linux/drivers/gpu/drm/panel/panel-novatek-nt39016.c

## Purpose
This SPI/regmap driver supports Novatek NT39016 TFT LCD panels with a DPI output interface, currently the Kingdisplay KD035G6-54NT. It manages controller register initialization over 3-wire SPI and publishes RGB bus formats and fixed DPI modes.

## Important APIs/Data Structures
`enum nt39016_regs` names the controller registers. `struct nt39016_panel_info` contains mode array, physical size, bus format, and bus flags. `struct nt39016` stores the DRM panel, regmap, power regulator, matched panel info, and reset GPIO. `nt39016_panel_regs` is the initialization register sequence. `nt39016_regmap_config` describes 6-bit registers, 2 pad bits, 8-bit values, write mask, inaccessible ranges, and flat cache.

## Control Flow
Probe allocates a DPI panel, reads match data, gets `power` and reset GPIO, configures SPI as 8-bit `SPI_MODE_3 | SPI_3WIRE`, initializes regmap, resolves optional backlight, and adds the panel. Prepare enables the regulator, pulses reset, then writes the full init table. Enable writes the system register with reset and standby bits set, optionally delaying before backlight. Disable leaves reset deasserted but clears standby, and unprepare asserts reset and disables power. Remove removes the panel and calls disable/unprepare.

## Dependencies
Dependencies include SPI, regmap, regulator, GPIO, DRM panel/mode APIs, media bus format constants, and `drm_panel_of_backlight`.

## Integration Points
The OF compatible `kingdisplay,kd035g6-54nt` maps to `kd035g6_info`, which supplies 320x240 60 Hz and 50 Hz modes and RGB888 DPI bus metadata. Display pipelines integrate through `DRM_MODE_CONNECTOR_DPI`, not DSI.

## Risks
Regmap access-table limits must match controller protocol; wrong register widths or write flag break all init writes. Remove performs power-down calls after `drm_panel_remove`, so those callbacks must remain safe outside normal panel sequencing. The first mode is not marked preferred when more than one mode exists.

## Test/Build Signals
Build signals require SPI and REGMAP_SPI support. Runtime checks should verify SPI setup, successful `regmap_multi_reg_write`, bus format propagation, two mode enumeration, and clean power cycling with the reset GPIO.
