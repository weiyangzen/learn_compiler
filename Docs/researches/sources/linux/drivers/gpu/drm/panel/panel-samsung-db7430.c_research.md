# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-db7430.c

## Purpose
This file drives Samsung LMS397KF04 480x800 DPI RGB panels using the DB7430 controller over SPI-backed MIPI DBI. It exposes the panel as a DPI connector while using SPI only for command/control initialization.

## Important APIs/Data Structures
`struct db7430` contains the device, `mipi_dbi` transport, DRM panel, reset GPIO, and `vci`/`vccio` regulators. `db7430_480_800_mode` describes the fixed DPI mode, bus flags, and physical size. `db7430_drm_funcs` connects the panel lifecycle to power, display, and mode callbacks.

## Control Flow
Probe allocates a DPI panel, gets regulators and reset GPIO, initializes DBI over SPI with `mipi_dbi_spi_init()`, obtains optional DT backlight, and adds the panel. `prepare()` enables regulators, resets the controller, and sends address mode, panel driving, source/gate timing, RGB sync, gamma, bias, DCDC, and VCL commands. `enable()` exits sleep, performs NVM load, enables CABC-related settings, then turns the display on. `disable()` sends display-off and sleep-in. `unprepare()` asserts reset and disables regulators.

## Dependencies
The driver depends on DRM panel/modes, MIPI DBI SPI helpers, SPI core, regulator bulk APIs, GPIO descriptors, media bus formats, and DCS command definitions.

## Integration Points
It binds to `samsung,lms397kf04` and SPI ID `lms397kf04`. The display path is RGB DPI; connector display info advertises `MEDIA_BUS_FMT_RGB888_1X24`, 8 bpc, and negative pixel-data edge.

## Risks
Initialization has many undocumented or vendor-derived DB7430 command values. Error returns from many `mipi_dbi_command()` calls are not checked, so partial initialization may only show up as a blank or misconfigured panel. The address mode write is intentionally duplicated because the first command can be unreliable.

## Test/Build Signals
Compile with DRM_MIPI_DBI and SPI support. Runtime signals include successful DBI SPI init, regulator/GPIO acquisition, fixed 480x800 mode discovery, external backlight binding, and stable panel orientation/color order after the duplicated address-mode command.
