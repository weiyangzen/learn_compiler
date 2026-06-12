# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-s6e88a0-ams452ef01.c

## Purpose
This file implements a simpler DSI DRM panel driver for the Samsung AMS452EF01 AMOLED panel with an S6E88A0 controller. It manages two regulators, reset, vendor initialization, and a fixed 540x960 mode.

## Important APIs/Data Structures
`struct s6e88a0_ams452ef01` stores the DRM panel, DSI device, `vdd3`/`vci` supplies, and reset GPIO. `s6e88a0_ams452ef01_mode` is the fixed display mode. `s6e88a0_ams452ef01_panel_funcs` provides prepare, unprepare, and get_modes.

## Control Flow
Probe allocates the panel, gets regulators/reset, configures two-lane RGB888 video burst DSI, adds the panel, and attaches. `prepare()` enables regulators, runs a high-low-high reset sequence, and calls `on()`. The on sequence enters LPM, unlocks level-2 commands, sets pixel-clock divider polarity, exits sleep, writes default gamma/AOR/ELVSS/power-save/gamma-update commands, locks the key, and turns display on. `unprepare()` clears LPM, sends display-off and sleep-in, asserts reset low, and disables regulators.

## Dependencies
The driver depends on DRM MIPI DSI, DRM panel/mode helpers, regulator bulk APIs, GPIO descriptors, OF matching, delays, and MIPI DCS helpers.

## Integration Points
It binds to `samsung,s6e88a0-ams452ef01` and registers as `panel-s6e88a0-ams452ef01`. It does not register a backlight device; brightness is initialized to static default gamma/AOR values.

## Risks
No backlight API means user brightness changes are not supported by this driver. The reset polarity and sequence differ from the AMS427AP24 sibling, so board descriptions must be exact. Vendor writes use accumulated multi-context errors, but shutdown errors are not returned from `unprepare()`.

## Test/Build Signals
Build with DRM_MIPI_DSI and regulator/GPIO support. Runtime signals include fixed 540x960 mode, two-lane DSI attach, successful default gamma initialization, display-on after sleep-out, and correct off/sleep-in timing during unprepare.
