# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-ams639rq08.c

## Purpose
This file drives the Samsung AMS639RQ08 command-mode DSI panel. It provides fixed 1080x2340 timings, vendor initialization, four-supply power control, reset sequencing, and a raw DCS backlight with readback.

## Important APIs/Data Structures
`struct ams639rq08` stores the DRM panel, DSI endpoint, reset GPIO, and bulk supplies. `ams639rq08_supplies` lists `vdd3p3`, `vddio`, `vsn`, and `vsp`. The `ams639rq08_panel_funcs` table supplies prepare, unprepare, and get-modes callbacks. Backlight operations include both `update_status` and `get_brightness` using large DCS brightness helpers.

## Control Flow
Probe allocates the panel, acquires regulators and reset GPIO, sets four-lane RGB888 burst/noncontinuous/LPM DSI mode, creates the backlight, adds the panel, and attaches to DSI. `prepare()` enables supplies, resets, then runs `ams639rq08_on()`. The on path unlocks command levels, configures bias/current, exits sleep, enables TE, writes porch/OFC/error-detection settings, initializes brightness state, disables power saving, waits, and turns the display on. `unprepare()` calls display-off/sleep-in, waits 120 ms, asserts reset, and disables supplies.

## Dependencies
This driver depends on DRM panel and helper APIs, MIPI DSI multi-context helpers, regulator bulk management, GPIO descriptors, and the backlight subsystem.

## Integration Points
It matches `samsung,ams639rq08` and registers `panel-samsung-ams639rq08`. It uses `drm_connector_helper_get_modes_fixed()` for the mode and sets `prepare_prev_first`. The backlight has a 0 to 2047 range and toggles out of LPM for brightness transactions.

## Risks
The on sequence relies on opaque manufacturer command writes. Brightness read/write paths clear `MIPI_DSI_MODE_LPM` and only restore it after success, making error handling important. The off path ignores accumulated multi-context errors.

## Test/Build Signals
Build should cover DRM MIPI DSI, regulator, GPIO, and backlight code. Runtime signals include attach success, a 1080x2340 connector mode, working brightness set/get around the 2047 maximum, and no DSI accumulated errors during initialization.
