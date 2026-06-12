# Research: sources/linux/drivers/gpu/drm/rockchip/rockchip_drm_vop2.h

## Purpose
`rockchip_drm_vop2.h` defines the VOP2 hardware abstraction used by the VOP2 implementation and SoC data. It contains version constants, feature flags, endpoint helpers, window register indices, video-port/window/controller data structures, register offsets/bitfields, regmap access helpers, conversion helpers, and the component-ops declaration.

## Important APIs/Data Structures
- Version macros identify VOP2 generations such as RK3568, RK3588, RK3528, RK3562, and RK3576.
- Feature flags describe global GRF/PMU availability, VP 10-bit output support, AFBDC/cluster windows, and internal power domains.
- Endpoint predicates such as `vop2_output_if_is_hdmi()` and `vop2_output_if_is_mipi()` classify VOP2 endpoint IDs.
- `enum vop2_win_regs` indexes per-window regmap fields for linear, scaling, cluster, and AFBC registers.
- `struct vop2_win_data`, `struct vop2_video_port_data`, `struct vop2_ops`, and `struct vop2_data` describe window capabilities, video-port limits, SoC-specific operations, and global hardware layout.
- Runtime structs `vop2_win`, `vop2_video_port`, and `vop2` are declared here because the implementation and helper inlines access them directly.
- Inline helpers wrap regmap reads/writes, window-field writes, CRTC/plane container conversions, cluster-window detection, and config-done writes.

## Control Flow
The header's data structures drive controller setup. VOP2 bind reads `vop2_data`, initializes `vop2_win` regmap fields based on cluster or smart register descriptions, creates CRTCs for available video ports, and uses `vop2_ops` callbacks during atomic enable/begin to configure muxes and overlays. The config-done helper commits staged VP/window writes to hardware.

## Dependencies
- Includes Linux regmap, DRM modes, Rockchip VOP2 dt-binding endpoint IDs, shared Rockchip DRM state, and legacy VOP scaling/register helpers.
- Depends on SoC-specific data providers that populate `struct vop2_data` and register-field arrays.
- The implementation relies on these bitfields for regmap writes and on endpoint macros for mux handling.

## Integration Points
- `extern const struct component_ops vop2_component_ops` is consumed by the platform-driver registration layer.
- `struct vop2_ops` is the main SoC-specialization boundary for interface mux, background delay, and overlay setup.
- `struct rockchip_crtc_state` fields from `rockchip_drm_drv.h` are consumed alongside VOP2 bus/output helpers.
- VOP2 endpoint IDs from dt-bindings connect OF graph routing to encoder and mux programming.

## Risks
- The header contains a very large register ABI surface; a single wrong offset, bitmask, or enum index can corrupt unrelated hardware state.
- Regmap-field arrays must stay aligned with `VOP2_WIN_MAX_REG`; missing fields can surface as allocation failures or invalid writes.
- Version comparisons assume newer SoCs have numerically larger `VOP2_VERSION()` values, as noted in the header.
- Config-done write-mask behavior differs by generation, so helper changes must preserve RK356x and newer write semantics.

## Test/Build Signals
- Build should validate struct/enum consistency across VOP2 implementation and SoC data.
- Runtime register dumps and debugfs summaries are strong validation tools for the register definitions in this header.
- Modeset tests across RK356x/RK3588/RK3576-class hardware should exercise endpoint helpers, config-done behavior, and register-field mappings.
