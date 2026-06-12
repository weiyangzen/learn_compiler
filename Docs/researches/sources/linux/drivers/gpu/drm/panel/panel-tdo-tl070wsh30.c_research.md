# Research: sources/linux/drivers/gpu/drm/panel/panel-tdo-tl070wsh30.c

## Purpose
This file implements a MIPI DSI DRM panel driver for the TDO TL070WSH30 1024x600 panel. It provides simple power/reset sequencing, standard DCS sleep/display commands, fixed mode reporting, and DT backlight integration.

## Important APIs/data structures
`struct tdo_tl070wsh30_panel` embeds a DRM panel and stores the DSI link, one `power` regulator, and reset GPIO. `default_mode` defines the 1024x600 timing, physical size, and sync flags. The panel callback table implements `prepare`, `unprepare`, and `get_modes`.

## Control flow
Probe configures the DSI device for four-lane RGB888 video burst LPM mode, allocates state, initializes resources through `tdo_tl070wsh30_panel_add()`, and attaches to the DSI host. `prepare()` enables the regulator, toggles reset, waits 200 ms, exits sleep, waits 200 ms, sends display-on, and waits 20 ms. `unprepare()` sends display-off, waits, sends sleep-in, waits, and disables the regulator. `get_modes()` duplicates the fixed mode and fills width, height, and 8 bpc display info.

## Dependencies
The driver depends on DRM panel/modes, MIPI DSI, MIPI DCS definitions, GPIO, regulators, DT/OF match data, delay helpers, and `drm_panel_of_backlight()`.

## Integration points
The DSI driver matches `tdo,tl070wsh30`. The panel is exposed as a DSI connector with a single 1024x600 mode. The backlight is supplied by the standard panel OF backlight binding.

## Risks
Error paths in `prepare()` disable the regulator but do not restore reset state after failed sleep-out/display-on commands. `unprepare()` returns immediately on sleep-in failure, leaving the regulator enabled. The driver assumes the DSI host accepts video burst LPM mode flags exactly as configured. Timing is simple but long; shortening delays would need hardware testing.

## Test/build signals
Build with MIPI DSI, regulator, GPIO, and DRM panel support. Runtime validation should check regulator and reset polarity, DSI attach, standard DCS command success, correct 1024x600 mode and 8 bpc metadata, backlight binding, and clean detach/remove.
