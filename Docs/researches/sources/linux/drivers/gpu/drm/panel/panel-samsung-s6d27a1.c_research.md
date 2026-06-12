# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-s6d27a1.c

## Purpose
This file drives Samsung S6D27A1 480x800 DPI RGB panels through SPI-backed MIPI DBI command control. The display data path is DPI, while SPI initializes and controls the panel.

## Important APIs/Data Structures
`struct s6d27a1` contains the device, DBI bus object, DRM panel, reset GPIO, and `vci`/`vccio` regulators. `s6d27a1_dbi_read_commands` whitelists ID read commands. `s6d27a1_480_800_mode` defines the fixed DPI mode. `s6d27a1_drm_funcs` wires panel lifecycle operations.

## Control Flow
Probe allocates a DPI panel, gets regulators/reset, initializes DBI over SPI, installs readable command IDs, binds an optional backlight, and adds the panel. `prepare()` powers on, resets, sends sleep-out twice, unlocks level-2 commands, writes resolution, panel, power, display, source, and gate settings, locks commands, and reads/logs MTP ID. `enable()` sends display-on. `disable()` sends display-off. `unprepare()` enters sleep, waits, resets, and disables regulators.

## Dependencies
The driver depends on DRM MIPI DBI, SPI, DRM panel/modes, regulator bulk APIs, GPIO, media bus formats, and MIPI DCS definitions.

## Integration Points
It binds to `samsung,s6d27a1` as an SPI driver named `s6d27a1-panel`. Connector metadata reports RGB888 1x24, 8 bpc, and negative pixel-data drive edge for the DPI pipeline.

## Risks
Many `mipi_dbi_command()` calls ignore return values, so initialization failures may not abort prepare. The double sleep-out is intentional but suggests fragile wake behavior. ID read failures only log errors and do not block use.

## Test/Build Signals
Compile with SPI and DRM_MIPI_DBI. Runtime checks include DBI SPI initialization, fixed 480x800 mode, successful MTP ID read logs when the bus supports reads, external backlight binding, and correct DPI bus timing/edge on target hardware.
