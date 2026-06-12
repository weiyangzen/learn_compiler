# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-ltl106hl02.c

## Purpose
This file implements a video-mode DSI DRM panel driver for the Samsung LTL106HL02-001 1920x1080 panel. It performs simple regulator, optional reset GPIO, sleep-out/display-on sequencing, and fixed-mode reporting.

## Important APIs/Data Structures
`struct samsung_ltl106hl02` holds the DRM panel, DSI device, power regulator, and optional reset GPIO. `samsung_ltl106hl02_mode` provides fixed 1920x1080 timing and panel dimensions. `samsung_ltl106hl02_panel_funcs` supplies prepare, unprepare, and get-modes callbacks.

## Control Flow
Probe allocates the panel, gets the `power` regulator and optional `reset` GPIO, configures four-lane RGB888 video/LPM DSI, binds an optional DT backlight, adds the panel, and attaches to DSI. `prepare()` enables the regulator, optionally toggles reset, exits sleep, waits 70 ms, turns the display on, and waits 5 ms. `unprepare()` turns display off, waits, enters sleep mode, waits 150 ms, asserts reset if present, and disables the regulator.

## Dependencies
The driver depends on DRM panel/probe helpers, MIPI DSI multi-context helpers, regulator and GPIO consumer APIs, property/mod device table headers, and optional DRM panel backlight lookup.

## Integration Points
It binds to `samsung,ltl106hl02-001` and registers as `panel-samsung-ltl106hl02`. Mode discovery uses `drm_connector_helper_get_modes_fixed()`, so the panel exposes exactly one preferred mode.

## Risks
The panel has minimal vendor setup, so correctness depends heavily on the DSI host honoring video-mode timing. `prepare()` returns accumulated DSI errors after power has already been enabled; a failure path does not undo the regulator enable. Reset GPIO is optional, so boards without reset rely on panel state at power-up.

## Test/Build Signals
Compile with DRM_MIPI_DSI and regulator/GPIO support. Runtime signals include successful fixed 1920x1080 mode registration, `devm_mipi_dsi_attach()` success, external backlight discovery when present, and no accumulated DSI errors from sleep-out/display-on.
