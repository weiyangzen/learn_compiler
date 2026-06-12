# Research: sources/linux/include/drm/bridge/dw_mipi_dsi2.h

## Purpose
This header defines the platform interface for a second-generation DesignWare MIPI DSI controller. Compared with the original DSI header, it uses a `regmap` and explicitly models D-PHY versus C-PHY interface details.

## Important APIs/data structures
- `enum dw_mipi_dsi2_phy_type` distinguishes D-PHY and C-PHY.
- `struct dw_mipi_dsi2_phy_iface` reports PPI width and PHY type.
- `struct dw_mipi_dsi2_phy_timing` carries data HS-to-LP and LP-to-HS timing values.
- `struct dw_mipi_dsi2_phy_ops` provides PHY init, power control, interface query, lane Mbps calculation, timing calculation, and escape-clock lookup.
- `struct dw_mipi_dsi2_host_ops` provides DSI device attach/detach callbacks.
- `struct dw_mipi_dsi2_plat_data` holds the register map, maximum lanes, mode validation/fixup, input bus format negotiation, PHY/host ops, and private data.
- Lifecycle helpers are `dw_mipi_dsi2_probe()`, `dw_mipi_dsi2_remove()`, `dw_mipi_dsi2_bind()`, and `dw_mipi_dsi2_unbind()`.

## Control flow
A SoC driver creates platform data with a `regmap`, probes the common DSI2 core, and binds it to an encoder. Bridge negotiation calls the mode and format callbacks. Link enablement queries the PHY interface, computes lane rate and timings, powers the PHY, and then drives DSI output. DSI peripheral attach/detach can be forwarded through `host_ops`.

## Dependencies
The header includes `<linux/regmap.h>`, Linux types, and DRM atomic/bridge/connector/CRTC/modes headers. It forward declares DRM and MIPI DSI types and the opaque `dw_mipi_dsi2` instance.

## Integration points
Integration is mainly between Rockchip/SoC-specific platform code, DRM bridge chains, MIPI DSI host consumers, and PHY implementations. The D-PHY/C-PHY interface reporting is a key integration point for hardware that can operate in more than one physical mode.

## Risks
Incorrect PHY type/PPI width reporting can cause wrong register programming. The move to `regmap` means callers must supply a correctly configured map. Mode flags, lane count, pixel format, and C-PHY/D-PHY bandwidth math must be consistent. The header has no slave-link API, unlike the original DSI header, so dual-link support must be handled elsewhere if needed.

## Test/build signals
Compile-time signals are successful inclusion by DSI2 glue drivers and symbol resolution. Runtime signals include successful probe/bind, attach/detach of MIPI DSI devices, correct mode validation and bus format negotiation, and stable PHY power/timing behavior for both D-PHY and C-PHY capable platforms.
