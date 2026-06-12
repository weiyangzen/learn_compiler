# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dsi.c

## Purpose
`intel_dsi.c` provides common MIPI DSI helper routines shared by DSI platform implementations: panel power-cycle delay, shutdown handling, bitrate/timing calculations, mode validation, lightweight host/device allocation, and panel orientation selection.

## Important APIs/data structures
The file exports `intel_dsi_wait_panel_power_cycle()`, `intel_dsi_shutdown()`, `intel_dsi_bitrate()`, `intel_dsi_tlpx_ns()`, `intel_dsi_get_modes()`, `intel_dsi_mode_valid()`, `intel_dsi_host_init()`, and `intel_dsi_get_panel_orientation()`. It works primarily with `struct intel_dsi`, `struct intel_dsi_host`, `struct mipi_dsi_device`, and `struct intel_connector`.

## Control flow
Shutdown waits until the panel power-off duration satisfies the VBT-provided power-cycle delay. Bitrate is computed from pixel clock, pixel format bpp, and lane count. Mode validation delegates to panel validation, enforces max dotclock, and checks plane size. Host initialization allocates an i915-owned MIPI host and a synthetic DSI device rather than registering with the full driver model. Orientation lookup prefers connector panel VBT DSI orientation, then global VBT orientation, then normal orientation.

## Dependencies
The file depends on DRM MIPI DSI helpers, DRM logging, display core types, `intel_dsi.h`, and panel helpers.

## Integration points
DSI encoder implementations call these helpers during probe, mode validation, shutdown, and panel mode enumeration. `intel_dsi_vbt.c` fills many `struct intel_dsi` fields consumed here.

## Risks
`intel_dsi_bitrate()` falls back to 16 bpp if the pixel format is invalid, which keeps code running but can hide bad VBT parsing. Host initialization deliberately bypasses normal device-model registration, so lifetime assumptions stay local to i915.

## Test/build signals
Runtime signals include valid DSI modes, correct panel power-cycle delay on shutdown/reboot, plausible bitrate/TLPX calculations, and correct orientation properties from VBT.
