# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dsi_dcs_backlight.c

## Purpose
`intel_dsi_dcs_backlight.c` implements backlight control through MIPI DCS commands for DSI panels. It plugs DCS brightness operations into the i915 panel backlight function table.

## Important APIs/data structures
The exported function is `intel_dsi_dcs_init_backlight_funcs()`. Internal callbacks include `dcs_get_backlight()`, `dcs_set_backlight()`, `dcs_disable_backlight()`, `dcs_enable_backlight()`, and `dcs_setup_backlight()`. `dcs_bl_funcs` fills `struct intel_panel_bl_funcs` with setup, enable, disable, set, and get callbacks.

## Control flow
Setup initializes panel backlight min/max/level defaults for an 8-bit PWM-like DCS range. Set/get issue `mipi_dsi_dcs_set_display_brightness()` and `mipi_dsi_dcs_get_display_brightness()` through the DSI device. Enable/disable iterate DSI ports, manipulate DCS control-display bits, set brightness level, optionally set power-save mode, and wait on VLV FIFO empty for pre-Gen11 hardware.

## Dependencies
The file depends on DRM MIPI DSI helpers, video MIPI display opcodes, display core/types, `intel_dsi.h`, and its own header.

## Integration points
The panel/backlight subsystem calls the installed function table. The code uses `intel_connector->encoder`, converts to `intel_dsi`, and sends commands through `intel_dsi->dsi_hosts[port]->device`.

## Risks
The implementation assumes an 8-bit brightness range (`PANEL_PWM_MAX_VALUE`). Command failures are logged but many paths continue, so panels with partial DCS support may behave inconsistently. Dual-port iteration requires valid host/device setup for all active DSI ports.

## Test/build signals
Runtime signals include backlight sysfs changes mapping to DCS brightness, successful enable/disable without MIPI errors, correct brightness readback when supported, and no FIFO timeout issues on VLV/CHV-era hardware.
