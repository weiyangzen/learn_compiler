# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-ams581vf01.c

## Purpose
This file implements a command-mode DSI DRM panel driver for the Samsung AMS581VF01. It powers four supplies, resets the panel, sends vendor setup commands, exposes a fixed 1080x2340 mode, and registers a raw DSI backlight.

## Important APIs/Data Structures
`struct ams581vf01` holds the DRM panel, DSI device, reset GPIO, and bulk regulator array. `ams581vf01_supplies` names `vdd3p3`, `vddio`, `vsn`, and `vsp`. `ams581vf01_panel_funcs` provides prepare, unprepare, and get-modes hooks. Backlight is provided by `ams581vf01_bl_ops`, using large DCS brightness writes.

## Control Flow
Probe allocates the panel, gets regulators and reset GPIO, configures four DSI lanes in RGB888 burst/LPM mode, creates a backlight, adds the panel, and attaches to the DSI host. `prepare()` enables regulators, toggles reset, and calls `ams581vf01_on()`. The on sequence exits sleep, enables TE, unlocks command pages, sends MIC and sync settings, configures address ranges, sets brightness control, waits, and turns display on. `unprepare()` sends display-off/sleep-in plus a VCI operating-mode change, asserts reset, and disables regulators.

## Dependencies
The driver uses DRM panel/probe helpers, MIPI DSI multi-context helpers, regulator bulk APIs, GPIO consumer APIs, and Linux backlight core.

## Integration Points
It binds to `samsung,ams581vf01` and registers `panel-samsung-ams581vf01`. The panel is marked `prepare_prev_first`, meaning bridges/controllers should prepare the panel before earlier bridge elements. Backlight writes temporarily clear `MIPI_DSI_MODE_LPM`.

## Risks
The init sequence is mostly vendor-specific byte programming; small timing or command changes can break panel bring-up. `ams581vf01_off()` accumulates errors but returns void, so shutdown command failures are not propagated. Brightness update restores LPM only on successful write, so error paths can leave mode flags changed.

## Test/Build Signals
Compile with DRM_MIPI_DSI and BACKLIGHT support. Runtime checks include successful regulator acquisition, DSI attach, fixed 1080x2340 mode discovery, display-on completion without accumulated DSI errors, and 10-bit backlight range operation from 0 to 1023.
