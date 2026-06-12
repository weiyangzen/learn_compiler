# Research: sources/linux/drivers/gpu/drm/panel/panel-renesas-r61307.c

## Purpose
This driver supports Renesas R61307-based 768x1024 MIPI DSI panels, including HIT/KOE TX13D100VM0EAA compatibles. It programs panel address, pixel format, manufacturer protection, optional contrast/gamma/inversion settings, and standard DSI display lifecycle.

## Important APIs/Data Structures
`struct renesas_r61307` stores the DRM panel, DSI device, `vcc` and `iovcc` regulators, optional reset GPIO, and property-controlled booleans for contrast and inversion plus a gamma index. `gamma_setting` stores three selectable gamma tables plus sentinel row. MCS macros define manufacturer access, inversion, gamma, and contrast registers.

## Control Flow
Probe allocates the panel, gets both supplies and optional reset, reads `renesas,column-inversion`, `renesas,contrast`, and `renesas,gamma`, configures 4-lane RGB888 sync-pulse video DSI flags, resolves backlight, adds the panel, and attaches DSI with devm attach. Prepare enables `vcc`, delays, enables `iovcc`, delays, and resets. Enable exits sleep, sets address and pixel format, unlocks MACP, applies optional contrast/gamma/inversion, locks MACP, turns display on, and waits. Disable sends display-off and sleep. Unprepare asserts reset and disables supplies in reverse order.

## Dependencies
The driver uses DRM panel/probe helpers, MIPI DSI multi-context generic/DCS helpers, regulator APIs, optional GPIO, device property reads, and device-tree backlight parsing.

## Integration Points
OF compatibles are `hit,tx13d100vm0eaa` and `koe,tx13d100vm0eaa`. Device properties alter panel tuning without separate descriptors. The fixed mode is returned via `drm_connector_helper_get_modes_fixed`.

## Risks
The `renesas,gamma` property is used as an array index without bounds checking; invalid values can access beyond `gamma_setting`. If enabling `iovcc` fails after `vcc` is enabled, `vcc` is not disabled in that error path. Manufacturer command values are panel-specific and sensitive to property combinations.

## Test/Build Signals
Runtime signals include both regulators present, property parsing, DSI attach, fixed 768x1024 mode, optional gamma/inversion behavior, and backlight binding. Build requires DRM MIPI DSI, regulator, GPIO, and property APIs.
