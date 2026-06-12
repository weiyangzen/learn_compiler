# Research: sources/linux/drivers/gpu/drm/panel/panel-synaptics-tddi.c

## Purpose
This file implements a generic MIPI DSI DRM panel driver for Synaptics TDDI display panels. It relies on device tree panel timing data and small compatible-specific delay/lane descriptors rather than hard-coded full mode tables.

## Important APIs/data structures
`struct tddi_panel_data` stores DSI lane count and enable/disable delay values. `struct tddi_ctx` stores the DRM panel, DSI device, runtime `drm_display_mode`, raw backlight, descriptor data, bulk supplies, reset GPIO, and optional backlight GPIO. `tddi_supplies` defines `vio`, `vsn`, and `vsp`. Backlight updates send DCS brightness only while the panel is enabled.

## Control flow
Probe allocates the panel, reads match data, gets regulators, optional backlight and reset GPIOs, reads panel timings through `of_get_drm_panel_display_mode()`, registers a platform backlight, sets DSI lanes/format/mode flags, marks `prepare_prev_first`, adds the panel, and attaches with devm DSI attach. `prepare()` enables supplies, toggles reset, and drives the optional backlight GPIO. `enable()` writes power-save and control-display settings, exits sleep, waits per descriptor, syncs brightness, turns display on, and waits again. `disable()` sends display-off and sleep-in with descriptor waits. `unprepare()` turns off the backlight GPIO, asserts reset, and disables supplies.

## Dependencies
The driver depends on DRM panel/modes/probe helper, MIPI DSI multi-context helpers, OF display timing parsing, GPIO, regulator bulk APIs, backlight, and MIPI DCS definitions.

## Integration points
Compatible strings `syna,td4101-panel` and `syna,td4300-panel` select lane and delay data. DT supplies the actual display mode through panel timing properties. DRM uses `drm_connector_helper_get_modes_fixed()` to expose that mode.

## Risks
The reset and backlight GPIOs are optional but later used unconditionally through gpiod helpers; NULL-safe behavior is expected but board descriptions should still be reviewed. There is no panel-specific vendor init beyond standard DCS commands, so unsupported TDDI variants may need additional sequences. Brightness updates before enable are intentionally ignored, which can surprise tests that expect DCS writes immediately after backlight registration.

## Test/build signals
Build with MIPI DSI, OF display timing, backlight, GPIO, and regulator support. Runtime checks should validate DT timing parsing, lane selection per compatible, optional GPIO polarity, regulator sequencing, brightness synchronization on enable, and fixed-mode reporting.
