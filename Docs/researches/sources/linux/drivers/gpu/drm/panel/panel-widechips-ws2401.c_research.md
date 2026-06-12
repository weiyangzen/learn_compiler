# Research: sources/linux/drivers/gpu/drm/panel/panel-widechips-ws2401.c

## Purpose
This file implements a DRM panel driver for the WideChips WS2401 controller used by the Samsung LMS380KF01 480x800 DPI RGB panel. Unlike the DSI panel files, it controls the panel over SPI using the MIPI DBI abstraction while exposing a DPI panel to DRM.

## Important APIs/Data Structures
`struct ws2401` stores the device, `struct mipi_dbi`, embedded `drm_panel`, physical dimensions, reset GPIO, two regulators, and whether the internal backlight is used. The file defines many WS2401 command constants for power, gamma, VCOM, panel control, and backlight. Important APIs include `mipi_dbi_spi_init()`, `mipi_dbi_command()`, `mipi_dbi_command_read()`, `drm_panel_of_backlight()`, `devm_backlight_device_register()`, `drm_display_info_set_bus_formats()`, and `module_spi_driver()`.

## Control Flow
Probe allocates the panel, gets `vci` and `vccio`, gets reset GPIO, initializes the DBI-over-SPI bus, configures readable ID commands, briefly powers the panel to read MTP ID, powers it off, obtains an external backlight if available, otherwise registers an internal backlight, and adds the panel. `prepare()` powers regulators, toggles reset, exits sleep twice, unlocks level 2 commands, programs resolution, pixel format, power, gamma, and backlight mode. `enable()` sends display on. `disable()` sends display off. `unprepare()` disables internal backlight if present, enters sleep, and powers off.

## Dependencies
The driver depends on DRM panel/modes/MIPI DBI helpers, Linux SPI, GPIO, regulator, backlight, media bus format, and MIPI DCS definitions. It binds to `"samsung,lms380kf01"` or the SPI ID `"lms380kf01"`.

## Integration Points
It integrates with SPI as a `spi_driver`, with DRM as a DPI connector panel, with the DBI helper for command transport, and with either an external device-tree backlight or a panel-internal backlight. Connector display info advertises RGB888 bus format and negative-edge pixel data.

## Risks
The initialization sequence is tuned to a single known panel and includes undocumented voltage/gamma values. Probe intentionally powers the panel to read IDs, so failures in early power sequencing can affect later registration. Internal backlight use requires leaving the level 2 command password open, while external backlight closes it; mixing those assumptions can break brightness control. DBI read support depends on the SPI wiring and `read_commands`.

## Test/Build Signals
Build signals include successful compilation with SPI, DRM DBI, regulator, GPIO, and backlight support. Runtime signals include MTP ID read logging, one preferred 480x800 DPI mode with RGB888 bus format, correct display-on/off behavior, and either external backlight discovery or successful internal backlight registration.
