# Research: sources/linux/drivers/gpu/drm/panel/panel-boe-td4320.c

## Purpose
Implements a generated-style MIPI DSI DRM panel driver for the BOE TD4320 1080x2340 FHD+ video-mode panel.

## Important APIs/data structures
- `struct boe_td4320` stores DRM panel, DSI device, const regulator-bulk pointer, and reset GPIO.
- `boe_td4320_supplies[]` lists `iovcc`, `vsn`, and `vsp`.
- On/off helpers use `mipi_dsi_multi_context` and DCS/generic command sequences.
- DRM panel callbacks implement prepare, unprepare, and get-modes.

## Control flow
- Probe allocates the DSI panel, gets const regulator bulk data, gets reset GPIO, configures four-lane RGB888 video-burst DSI flags, marks `prepare_prev_first`, acquires optional backlight, registers the panel, and attaches to the DSI host.
- Prepare enables regulators, toggles reset, sends vendor init commands, sets brightness/control/power-save values, exits sleep, turns display on, and unwinds on failure.
- Unprepare sends display-off and sleep commands, asserts reset, and disables regulators.
- Get-modes delegates to `drm_connector_helper_get_modes_fixed()` with a fixed 1080x2340 mode.

## Dependencies
Uses Linux regulator, GPIO, delay, OF module matching, video MIPI display constants, and DRM DSI/panel/probe-helper APIs.

## Integration points
Bound by compatible `boe,td4320`. Integrates with MIPI DSI host, device-tree backlight, and regulator supplies named in the descriptor.

## Risks
Generated command sequences are opaque and timing-sensitive. `boe_td4320_on()` forces LPM mode while off clears it, so mode-flag state after failures must be considered. Prepare failure disables regulators but leaves the panel dependent on reset state and host state. The fixed mode helper must preserve preferred/type semantics expected by connectors.

## Test/build signals
Build with `CONFIG_DRM_PANEL_BOE_TD4320`. Runtime signals include regulator bulk enable, reset waveform, DSI attach, visible 1080x2340 mode, backlight binding, and clean failure unwinds for DSI command errors.
