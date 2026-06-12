# Research: sources/linux/drivers/gpu/drm/panel/panel-visionox-g2647fb105.c

## Purpose
This file implements a MIPI DSI DRM panel driver for the Visionox G2647FB105 AMOLED panel. It handles four regulators, reset, a concise vendor initialization sequence, fixed 1080x2340 timing, and a large-range DCS brightness backlight.

## Important APIs/data structures
`struct visionox_g2647fb105` stores the DRM panel, DSI device, reset GPIO, and const bulk supplies. `visionox_g2647fb105_supplies` names `vdd3p3`, `vddio`, `vsn`, and `vsp`. `visionox_g2647fb105_on()` writes vendor setup commands, enables TE, sets brightness to zero, exits sleep, waits, and turns display on. The backlight callback uses `mipi_dsi_dcs_set_display_brightness_large()` with a 0-2047 range.

## Control flow
Probe allocates state, gets const regulators, reset GPIO, sets DSI to four-lane RGB888 video burst LPM/non-continuous clock, initializes the panel, creates the backlight, adds the panel, and attaches with devm DSI attach. `prepare()` enables regulators, toggles reset, and runs the on sequence. `unprepare()` sends display-off and sleep-in, asserts reset, and disables regulators. `get_modes()` duplicates the 1080x2340 mode and dimensions.

## Dependencies
The driver depends on DRM panel/modes, MIPI DSI multi-context helpers, GPIO, regulator bulk const APIs, backlight, OF match data, and delay helpers.

## Integration points
The DSI driver matches `visionox,g2647fb105`. DRM exposes a DSI connector with one preferred mode. The raw backlight is assigned to `panel.backlight`, and devm DSI attach simplifies remove to panel removal only.

## Risks
On initialization failure in `prepare()`, regulators remain enabled because the error path returns after logging without disabling supplies or asserting reset. `ctx->panel.prepare_prev_first` is set before and after `drm_panel_init()`, with the pre-init assignment ineffective. Brightness update clears LPM and restores it only after a successful DCS command; an error can leave LPM cleared. The vendor command sequence is not self-describing.

## Test/build signals
Build with MIPI DSI, regulator, GPIO, backlight, and DRM panel support. Runtime validation should check all four rails, reset polarity, DSI attach, 1080x2340 mode, TE/display-on sequencing, large brightness range behavior, and cleanup after prepare failures.
