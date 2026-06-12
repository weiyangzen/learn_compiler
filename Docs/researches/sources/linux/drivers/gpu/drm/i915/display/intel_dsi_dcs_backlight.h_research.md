# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dsi_dcs_backlight.h

## Purpose
`intel_dsi_dcs_backlight.h` declares the integration hook for MIPI DSI DCS-based backlight support.

## Important APIs/data structures
The header forward-declares `struct intel_connector` and declares `intel_dsi_dcs_init_backlight_funcs(struct intel_connector *intel_connector)`.

## Control flow
DSI connector setup calls the initializer when the panel should use DCS brightness commands. The implementation installs a backlight function table into the connector's panel state.

## Dependencies
The header has no include dependencies beyond its guard. Implementation dependencies live in the `.c` file.

## Integration points
This is the bridge between DSI panel discovery/VBT configuration and the generic Intel panel backlight framework.

## Risks
The declaration alone does not encode capability checks. Callers must only initialize DCS backlight functions for panels that support the required DCS commands.

## Test/build signals
Build coverage catches signature drift. Runtime validation is successful brightness setup and command operation on DSI panels using DCS control.
