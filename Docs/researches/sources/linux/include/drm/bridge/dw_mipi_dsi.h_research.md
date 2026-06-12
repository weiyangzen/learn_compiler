# Research: sources/linux/include/drm/bridge/dw_mipi_dsi.h

## Purpose
This header defines the platform-facing interface for the DesignWare MIPI DSI bridge/host. It lets SoC glue provide MMIO base, PHY operations, host attach/detach hooks, mode validation/fixup, and bridge bus format negotiation.

## Important APIs/data structures
- `struct dw_mipi_dsi_dphy_timing` carries D-PHY data/clock HS-to-LP and LP-to-HS timing values.
- `struct dw_mipi_dsi_phy_ops` provides PHY init, power on/off, lane Mbps calculation, D-PHY timing calculation, and escape-clock lookup.
- `struct dw_mipi_dsi_host_ops` provides DSI device attach/detach callbacks.
- `struct dw_mipi_dsi_plat_data` contains the MMIO base, maximum data lanes, mode validation/fixup callbacks, input bus format callback, PHY/host ops, and private data.
- Lifecycle helpers are `dw_mipi_dsi_probe()`, `dw_mipi_dsi_remove()`, `dw_mipi_dsi_bind()`, `dw_mipi_dsi_unbind()`, `dw_mipi_dsi_set_slave()`, and `dw_mipi_dsi_get_bridge()`.

## Control flow
The platform driver creates `dw_mipi_dsi_plat_data`, probes the common DSI core, and binds it to a DRM encoder. MIPI DSI peripheral attach/detach flows are delegated to optional host callbacks. During atomic checks and bridge negotiation, mode validation/fixup and input-bus-format callbacks are used. Enabling output requires PHY lane-rate, timing, escape clock, and power callbacks. Dual-DSI configurations can connect a slave instance with `dw_mipi_dsi_set_slave()`.

## Dependencies
The header includes Linux types and DRM atomic, bridge, connector, CRTC, and modes headers. It forward declares display mode, encoder, DSI device, platform device, and the opaque `dw_mipi_dsi` handle.

## Integration points
It integrates DRM bridge chains, MIPI DSI host registration, SoC PHY drivers, panel/bridge consumers, and dual-DSI topologies. The `get_input_bus_fmts` callback is an important bridge-state integration point for pixel-format negotiation.

## Risks
Lane count, format, mode flags, and PHY timing must agree or the panel link can fail despite successful compile. Dual-DSI slave setup must be ordered correctly. Optional callbacks need implementation-side guarding. Escape-clock and lane-rate calculations are platform-specific and sensitive to display modes.

## Test/build signals
Build signals are successful compilation of DW MIPI DSI glue drivers and link availability for the exported helpers. Runtime signals include DSI host attach, bridge bind, successful mode validation, correct lane Mbps/timing programming, working panel transfers, and correct teardown through unbind/remove.
