# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-s6e3fa7.c

## Purpose
This file implements a command-mode DSI DRM panel driver for a Samsung S6E3FA7 AMS559NK06 panel. It resets the panel, sends a compact vendor init sequence, exposes one fixed 1080x2220 mode, and registers a raw DSI backlight.

## Important APIs/Data Structures
`struct s6e3fa7_panel` stores DRM panel, DSI device, and reset GPIO. `s6e3fa7_panel_mode` defines fixed timing and physical size. `s6e3fa7_panel_funcs` provides prepare, unprepare, disable, and get-modes hooks. `s6e3fa7_panel_bl_ops` exposes large DCS brightness update/readback.

## Control Flow
Probe allocates the panel, gets reset GPIO, configures four-lane RGB888 burst/noncontinuous/LPM DSI, creates the backlight, adds the panel, and attaches. `prepare()` toggles reset and calls `s6e3fa7_panel_on()`. The on sequence exits sleep, waits 120 ms, enables TE, unlocks command page `0xf0`, writes a vendor `0xf4` payload, relocks, enables brightness control, and turns display on. `disable()` sends display-off and sleep-in with a 120 ms wait. `unprepare()` only asserts reset.

## Dependencies
The driver uses DRM panel/modes, MIPI DSI multi-context and brightness helpers, GPIO consumer APIs, and the backlight subsystem.

## Integration Points
It matches `samsung,s6e3fa7-ams559nk06` and registers as `panel-samsung-s6e3fa7`. Brightness is managed internally through a 0 to 1023 DCS range rather than via `drm_panel_of_backlight()`.

## Risks
No regulator is managed, so power sequencing must be handled elsewhere. `unprepare()` does not send sleep commands; it assumes `disable()` ran first. Brightness transactions do not toggle LPM mode, so host compatibility depends on accepting these commands under the configured mode flags.

## Test/Build Signals
Compile with DRM_MIPI_DSI and BACKLIGHT. Runtime signals include successful DSI attach, fixed 1080x2220 preferred mode, reset GPIO behavior, display-on DSI sequence without accumulated errors, and brightness set/get across the 10-bit range.
