# Research: sources/linux/drivers/gpu/drm/verisilicon/vs_bridge.c

## Purpose
Implements the Verisilicon internal bridge between a DC output/CRTC and the next downstream DRM bridge. It programs DPI or DP output format, bus polarity, panel running state, and commit bits.

## Important APIs/Data Structures
`vs_bridge_init()` allocates bridge, encoder, and connector plumbing. `struct vsdc_dp_format` maps Linux media bus formats to DC DP register encodings and YUV state. `vs_dpi_bridge_funcs` and `vs_dp_bridge_funcs` provide atomic bridge callbacks.

## Control Flow
Attach chains to `next_bridge`. Format callbacks advertise supported bus formats; DP input format validation rejects unsupported output formats. Atomic enable chooses DPI or DP programming, writes format registers, sets bus polarity and enable bits through `vs_bridge_enable_common()`, and commits. Disable clears panel start/running bits and commits.

## Dependencies
Uses DRM bridge, bridge connector, encoder, OF graph, media bus formats, regmap, `vs_bridge_regs.h`, `vs_crtc.h`, and `vs_dc.h`.

## Integration Points
Created per CRTC by `vs_drm_initialize()`. It uses `crtc->id` as output index and writes through `dc->regs`. Its downstream bridge comes from the device tree graph and becomes the connector-facing bridge chain.

## Risks
Bus format support is limited: DPI currently forces RGB888/FIXED. DP format mapping must match hardware bitfields. Polarity flags are interpreted directly from bridge state, so incorrect bridge negotiation can cause bad signal timing.

## Test/Build Signals
Build depends on DRM bridge connector helpers and media bus format constants. Runtime signals include successful bridge attach, format negotiation, enabled panel output, and absence of unknown format warnings.
