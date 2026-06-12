# Research: sources/linux/drivers/gpu/drm/panel/panel-sitronix-st7701.c

## Purpose
This file implements a DRM panel driver for Sitronix ST7701-based LCD panels. It supports both MIPI DSI panels and one SPI/MIPI DBI-controlled DPI panel, sharing one descriptor-driven core for command programming, regulator/reset sequencing, modes, orientation, and backlight discovery.

## Important APIs/data structures
The central state is `struct st7701`, which embeds `struct drm_panel`, stores DSI or DBI transport state, reset GPIO, two regulators, panel orientation, and a `write_command` function pointer. `struct st7701_panel_desc` carries per-panel mode, DSI lane/format data, sleep delay, gamma arrays, voltage values, bias settings, timing values, EOT policy, and a panel-specific GIP callback. The driver uses `ST7701_WRITE()` to route byte sequences through either `mipi_dsi_dcs_write()` or `mipi_dbi_command_stackbuf()`. Descriptor instances cover Techstar TS8550B, Densitron DMT028VGHMCMI-1A, Elida KD50T048A, Anbernic RG ARC/RG28XX, and Winstar WF40ESWAA6MNN0 panels.

## Control flow
`st7701_probe()` allocates the panel, reads match data, gets `VCC` and `IOVCC`, reset GPIO, orientation, panel backlight, initializes sleep delay, adds the panel, and registers cleanup. `st7701_dsi_probe()` binds the generic panel to DSI, validates `desc->lanes`, sets mode flags, format, lanes, and attaches. `st7701_spi_probe()` binds the generic panel to DBI over SPI with optional D/C GPIO. `prepare()` enables regulators, releases reset, runs `st7701_init_sequence()`, calls the descriptor GIP sequence, and leaves command2 disabled. `enable()` sends display-on; `disable()` sends display-off; `unprepare()` sends sleep-in, waits, asserts reset, waits again, then disables supplies.

## Dependencies
The file depends on DRM panel, DRM modes, MIPI DSI, MIPI DBI, SPI, GPIO, regulator, delay, OF match data, and panel orientation helpers. It is conditionally registered for SPI and DSI using `IS_ENABLED(CONFIG_SPI)` and `IS_ENABLED(CONFIG_DRM_MIPI_DSI)`.

## Integration points
Device tree compatible strings choose descriptor data. DSI hosts consume the panel through `mipi_dsi_driver`; SPI users consume it through `spi_driver`. DRM connectors receive one preferred fixed mode and orientation. Backlight integration is delegated to `drm_panel_of_backlight()`.

## Risks
Many GIP command sequences are vendor/BSP-derived and undocumented, so small byte changes are high risk and difficult to validate without target hardware. `ST7701_WRITE()` ignores individual command return values, so prepare can report success after failed writes. Descriptor voltage/timing values are converted into packed register fields; out-of-range or mismatched descriptors could silently program unintended values. The SPI and DSI drivers share the same `.name`, which is intentional but can complicate diagnostics.

## Test/build signals
Build coverage requires configurations with DRM panel, SPI, MIPI DBI, and/or MIPI DSI enabled. Useful runtime signals are successful probe, DSI attach or DBI init, stable panel reset/power timing, correct preferred mode, orientation propagation, backlight binding, and visible display-on after prepare/enable. Hardware testing is essential for each compatible because the GIP tables are panel-specific.
