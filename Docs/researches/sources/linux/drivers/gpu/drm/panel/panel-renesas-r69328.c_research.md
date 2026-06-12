# Research: sources/linux/drivers/gpu/drm/panel/panel-renesas-r69328.c

## Purpose
This driver supports Renesas R69328-based MIPI DSI panels, currently the JDI DX12D100VM0EAA. It provides a fixed 720x1280 mode, power/reset sequencing, manufacturer-protected power and gamma programming, and external backlight integration.

## Important APIs/Data Structures
`struct renesas_r69328` stores the DRM panel, DSI device, `vdd` and `vddio` regulators, and optional reset GPIO. MCS macros define manufacturer access protection, gamma tables A/B/C, and power settings. Panel callbacks are `prepare`, `enable`, `disable`, `unprepare`, and `get_modes`.

## Control Flow
Probe allocates the panel, gets `vdd`, `vddio`, and optional reset GPIO, configures 4-lane RGB888 sync-pulse video DSI flags, resolves backlight, adds the panel, and attaches DSI with devm attach. Prepare enables `vdd`, delays, enables `vddio`, delays, and resets. Enable sets address mode and 24-bit pixel format, exits sleep, unlocks manufacturer commands, writes power and gamma tables, locks commands, turns the display on, and waits 50 ms. Disable sends display-off, waits, and enters sleep. Unprepare asserts reset and disables both supplies.

## Dependencies
The file depends on DRM panel/probe helper APIs, MIPI DSI DCS/generic multi-context helpers, regulator APIs, optional GPIO, OF matching, and device-tree backlight parsing.

## Integration Points
The OF compatible is `jdi,dx12d100vm0eaa`. Integration is a 4-lane RGB888 DSI video panel with sync pulse, non-continuous clock, and LPM command flags. The fixed mode is returned through `drm_connector_helper_get_modes_fixed`.

## Risks
If enabling `vddio` fails after `vdd` is enabled, `vdd` is not disabled in the error path. Gamma and power command tables are hard-coded for the matched panel. There is no descriptor abstraction for variants, so new panels would need careful refactoring or separate conditionals.

## Test/Build Signals
Runtime checks should confirm both supplies, reset polarity, successful DSI attach, one preferred 720x1280 mode, backlight binding, and display-on after MACP-protected gamma/power writes. Build requires DRM MIPI DSI, regulator, GPIO, and backlight support.
