# Research: sources/linux/drivers/gpu/drm/panel/panel-boe-tv101wum-ll2.c

## Purpose
Implements a generated-style MIPI DSI DRM panel driver for the BOE TV101WUM-LL2 1200x1920 video-mode panel.

## Important APIs/data structures
- `struct boe_tv101wum_ll2` stores DRM panel, DSI device, reset GPIO, and const regulator-bulk pointer.
- `boe_tv101wum_ll2_supplies[]` lists `vsp` and `vsn`.
- On/off helpers use `mipi_dsi_multi_context` with DCS and generic command sequences.
- DRM panel callbacks implement prepare, unprepare, and get-modes.

## Control flow
- Probe allocates the DSI panel, acquires const regulators and reset GPIO, configures four-lane RGB888 video-burst/HSE DSI mode, marks `prepare_prev_first`, binds backlight, registers the panel, and attaches to the DSI host.
- Prepare enables regulators, performs a reset sequence with a 120 ms settle, sends sleep-exit and vendor configuration commands, turns display on, and unwinds reset/regulators on failure.
- Unprepare sends display-off/sleep/off commands while ignoring errors, asserts reset, and disables regulators.
- Get-modes returns a fixed 1200x1920 mode and relies on default bpc 8.

## Dependencies
Uses Linux regulator, GPIO, delay, OF, DRM MIPI DSI, panel, modes, and probe-helper APIs.

## Integration points
Bound by compatible `boe,tv101wum-ll2`. Integrates with a DSI host and a device-tree backlight. Regulator names must match `vsp` and `vsn`.

## Risks
Unprepare intentionally ignores DSI command failures, which keeps powerdown robust but can hide bus issues. DSI mode flags are changed to LPM in the on path and cleared in off path; failures may leave unexpected flag state. The fixed mode lacks explicit preferred flag assignment beyond helper behavior expectations.

## Test/build signals
Build with `CONFIG_DRM_PANEL_BOE_TV101WUM_LL2`. Runtime signals include DSI attach, regulator/reset sequencing, visible 1200x1920 output, backlight binding, and reliable suspend/resume power cycling.
