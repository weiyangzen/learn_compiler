# Research: sources/linux/drivers/gpu/drm/rockchip/dw_dp-rockchip.c

## Purpose
This file is the Rockchip wrapper for the Synopsys DesignWare DisplayPort bridge core. It creates a Rockchip DRM encoder, binds the generic DW DP bridge, creates a bridge connector, and translates bridge input bus format into Rockchip CRTC output mode.

## Important APIs/data structures
`struct rockchip_dw_dp` stores the generic `struct dw_dp *`, device pointer, and Rockchip encoder. `dw_dp_encoder_atomic_check()` is the main Rockchip-specific logic, mapping media bus formats to output modes such as YUV420, S888 dummy, or AAAA. Platform data entries set max link rate and pixel mode for RK3588 and RK3576.

## Control flow
Platform probe adds a component. Component bind allocates wrapper state, obtains matched DW DP platform data, initializes a DRM encoder, records the CRTC endpoint ID, attaches encoder helper callbacks, calls `dw_dp_bind()`, creates a bridge connector, and attaches it to the encoder. Remove deletes the component.

## Dependencies
The file depends on the component framework, DRM bridge connector helpers, OF DRM helpers, media bus formats, V4L2 color space constants, Rockchip DRM encoder state, and `drm/bridge/dw_dp.h`.

## Integration points
`rockchip_drm_drv.c` conditionally registers `dw_dp_driver`. The generic DW DP bridge provides DP protocol and bridge chain state; the Rockchip wrapper feeds the CRTC with output format, bus flags, and connector type.

## Risks
Atomic check assumes a valid first bridge and bridge state with populated `input_bus_cfg.format`. Unrecognized bus formats default to `ROCKCHIP_OUT_MODE_AAAA`, which may be safe for RGB but not necessarily for every future format. Platform data is minimal, so unsupported SoC variants require explicit additions.

## Test/build signals
Build requires `ROCKCHIP_DW_DP` and the DW DP bridge helper. Runtime signals include successful component bind, connector creation, valid bridge state during atomic check, correct bus format propagation, and working DP modes at the configured max link rate and pixel mode.
