# Research: sources/linux/drivers/gpu/drm/panel/panel-lxd-m9189a.c

## Purpose
This file provides a DRM MIPI-DSI panel driver for the LXD M9189A panel, generated from vendor device-tree data. It exposes a fixed 1024x600 mode and programs EK79007AD3 manufacturer commands.

## Important APIs/data structures
`struct m9189_panel` stores the DRM panel, DSI device, `"power"` regulator, reset GPIO, and standby GPIO. Manufacturer command constants name gamma registers and `EK79007AD3_PANEL_CTRL3`. Panel callbacks are in `m9189_panel_funcs`.

## Control flow
`lxd_m9189_probe()` manually allocates state with `devm_kzalloc()`, gets regulator and GPIOs, configures four-lane RGB888 DSI video burst, initializes the DRM panel, sets `prepare_prev_first`, attaches backlight, adds the panel, and attaches DSI. `prepare()` enables power, clears standby, performs reset, and calls `m9189_on()`. `m9189_on()` forces LPM, writes gamma and four-lane settings, exits sleep, and turns display on. `disable()` enters sleep and asserts standby. `unprepare()` asserts standby/reset and disables power.

## Dependencies
Dependencies include DRM panel/probe helpers, MIPI DSI multi-context helpers, one regulator, required reset and standby GPIOs, and optional DT backlight.

## Integration points
The OF compatible is `lxd,m9189a`; the driver registers as `panel-lxd-m9189a`. `DRM_MODE_CONNECTOR_DSI` is initialized manually through `drm_panel_init()` rather than `devm_drm_panel_alloc()`.

## Risks
The reset and standby polarities are central to operation and easy to misdescribe in DT. The source is generated from vendor data, so command semantics are sparse. `disable()` clears LPM before sending sleep, while `m9189_on()` sets LPM, so host behavior around low-power command mode should be verified.

## Test/build signals
Signals include successful GPIO/regulator acquisition, DSI attach, fixed 1024x600 mode, backlight discovery, correct standby behavior during disable/unprepare, and no accumulated DSI command errors when cycling prepare/disable.
