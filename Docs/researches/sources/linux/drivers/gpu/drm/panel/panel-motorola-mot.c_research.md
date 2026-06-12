# Research: sources/linux/drivers/gpu/drm/panel/panel-motorola-mot.c

## Purpose
This file implements a DRM MIPI-DSI panel driver for a Motorola MOT panel. It exposes a 540x960 mode and programs an ES2-specific vendor initialization sequence.

## Important APIs/data structures
`struct mot_panel` embeds the DRM panel, stores the DSI device, optional reset GPIO, and bulk supplies. `mot_panel_supplies[]` lists `"vddio"` and `"vdd"`. `mot_es2()` contains the gamma and vendor command sequence. `mot_panel_panel_funcs` supplies prepare, disable, unprepare, and get_modes callbacks.

## Control flow
`mot_panel_probe()` allocates the panel, gets supplies and reset GPIO, configures two-lane RGB888 DSI with LPM command mode flags, attaches a DT backlight, adds the panel, and attaches DSI using devm cleanup. `prepare()` enables both regulators, toggles reset, unlocks command pages, runs `mot_es2()`, sends display-on, and waits. `disable()` sends display-off and sleep-in. `unprepare()` delays, asserts reset, and disables supplies. `get_modes()` reports the fixed mode.

## Dependencies
The driver depends on DRM panel/probe helpers, MIPI DSI generic and DCS multi-context helpers, bulk regulators, optional reset GPIO, and optional device-tree backlight.

## Integration points
It binds through `compatible = "motorola,mot-panel"` as `panel-motorola-mot`. The panel uses `DRM_MODE_CONNECTOR_DSI`, two data lanes, and command/LPM-style DSI flags rather than video mode flags.

## Risks
The compatible is generic to Motorola rather than a panel model, which could encourage accidental reuse for incompatible hardware. `mot_es2()` is hard-coded and variant-specific. The optional reset GPIO is dereferenced unconditionally in reset/unprepare paths, relying on gpiod optional APIs tolerating NULL descriptors.

## Test/build signals
Signals include successful bulk regulator acquisition, devm DSI attach, fixed 540x960 mode, backlight lookup, no accumulated DSI errors during ES2 init, and correct blank/unblank behavior with two-lane DSI hosts.
