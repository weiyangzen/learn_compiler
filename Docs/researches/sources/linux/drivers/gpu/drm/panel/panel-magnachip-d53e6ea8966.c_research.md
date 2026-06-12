# Research: sources/linux/drivers/gpu/drm/panel/panel-magnachip-d53e6ea8966.c

## Purpose
This driver supports the Samsung AMS495QA01 OLED panel using a Magnachip d53e6ea8966-style controller path. It is a hybrid design: SPI/MIPI-DBI sends controller commands while a registered DSI child carries video.

## Important APIs/data structures
`struct d53e6ea8966` stores the DBI handle, DRM panel, reset/enable GPIOs, `vdd` and optional `elvdd` regulators, registered DSI child, backlight device, and selected `d53e6ea8966_panel_info`. Panel info contains modes, size, bus flags, an init callback, and optional backlight registration. Gamma and ELVSS tables drive OLED brightness through `ams495qa01_update_gamma()`.

## Control flow
`d53e6ea8966_probe()` initializes DBI over SPI, finds the DSI bus with `drm_of_get_dsi_bus()`, registers a DSI child, configures two-lane RGB888 video-burst DSI flags, registers a panel-specific backlight if present, adds the DRM panel, and attaches DSI. `prepare()` enables supplies, optional enable GPIO, resets the panel, and runs the panel init sequence over DBI. `enable()` exits sleep and turns display on over DBI. `disable()` sends display-off/sleep-in. `unprepare()` deasserts enable/reset and disables supplies.

## Dependencies
The driver depends on SPI, MIPI DBI, MIPI DSI device registration/attach, DRM OF DSI bus lookup, regulator/GPIO APIs, media bus flags, and backlight core.

## Integration points
It binds via `compatible = "samsung,ams495qa01"` or SPI ID `ams495qa01` and exposes a DSI connector despite probing as an SPI driver. The panel reports two modes, 60 Hz preferred and 50 Hz secondary, with RGB888 bus format.

## Risks
The hybrid bus model has more failure points than pure SPI or pure DSI: DBI init, DSI host discovery, DSI child registration, and DSI attach must all succeed. Brightness writes mutate gamma/ELVSS tables rather than a simple DCS brightness register. The optional `elvdd` regulator is silently ignored when absent.

## Test/build signals
Signals include successful SPI DBI init, DSI host lookup, DSI child attach, OLED init command completion, backlight registration and gamma stepping, both display modes exposed, and clean panel remove without orphaning the DSI child.
