# Research: sources/linux/drivers/gpu/drm/rockchip/rockchip_vop2_reg.c

## Purpose

This file describes Rockchip VOP2 display controller variants and provides the SoC-specific operations used by the generic VOP2 DRM component. It maps supported formats, modifiers, windows, video ports, register fields, dump ranges, overlay routing, alpha programming, display interface muxing, clock-divider setup, and platform-driver matching for RK3566, RK3568, RK3576, and RK3588-family controllers.

## Important APIs/Data Structures

- `struct vop2_alpha`, `union vop2_alpha_ctrl`, and `struct vop2_alpha_config` model the hardware alpha-control words written into cluster, overlay, and HDR mixers.
- Format and modifier tables (`formats_cluster`, `formats_rk3576_cluster`, `formats_esmart`, `formats_rk356x_esmart`, `formats_rk3576_esmart`, `formats_smart`, `format_modifiers`, `format_modifiers_afbc`, `format_modifiers_rk3576_afbc`) define the DRM fourcc/modifier capabilities exposed through window descriptors.
- Register-field tables (`rk3568_vop_cluster_regs`, `rk3568_vop_smart_regs`, `rk3576_vop_cluster_regs`, `rk3576_vop_smart_regs`) map logical `VOP2_WIN_*` fields to physical register offsets and bit ranges.
- `struct vop2_video_port_data`, `struct vop2_win_data`, `struct vop2_regs_dump`, `struct vop2_ops`, and `struct vop2_data` tables are the main integration contracts consumed by the VOP2 core driver.
- SoC operations include `rk3568_set_intf_mux`, `rk3576_set_intf_mux`, `rk3588_set_intf_mux`, `rk3568_vop2_setup_overlay`, `rk3576_vop2_setup_overlay`, `rk3568_vop2_setup_bg_dly`, and `rk3576_vop2_setup_bg_dly`.
- `vop2_dt_match` binds device-tree compatible strings to static `vop2_data` instances; `vop2_platform_driver` registers the component-backed platform driver.

## Control Flow

Device probing is deliberately small: `vop2_probe()` calls `component_add()` with `vop2_component_ops`, while `vop2_remove()` calls `component_del()`. Runtime behavior is driven by the VOP2 core through function pointers in each SoC's `vop2_ops`.

When an output is enabled, the relevant `setup_intf_mux` implementation selects the video port for the requested endpoint, programs polarity fields, and returns the required clock rate. RK3568 writes shared interface enable/polarity registers and may update `sys_grf` for RGB clock inversion. RK3576 uses per-interface control registers and VP clock dividers. RK3588 first derives CRU divider settings in `rk3588_calc_cru_cfg()`, then programs interface mux, polarity, GRF routing, and VP clock control.

Overlay setup collects active planes from the target CRTC, records the window mask, initializes per-window delay, configures cluster alpha where needed, programs layer/window routing, programs blend state for mixer stages, and writes delay registers. RK3568/RK3588 share a global layer/port-selection path guarded by `vop2->ovl_lock`, with polling helpers to wait for port and layer configuration to take effect. RK3576 uses per-video-port overlay layer selection and delay programming.

## Dependencies

This file depends on Linux platform/component infrastructure, OF matching, regmap writes through fields stored in `struct vop2`, DRM atomic plane/CRTC state, DRM fourcc/modifier definitions, and the VOP2-local declarations in `rockchip_drm_vop2.h`. It calls inline helpers such as `vop2_writel()`, `vop2_vp_write()`, `vop2_readl()`, `vop2_win_write()`, `vop2_cluster_window()`, `to_vop2_win()`, and `vop2_cfg_done()`.

## Integration Points

The static data is consumed by `rockchip_drm_vop2.c` through the `vop2_component_ops` registration. Device-tree compatibles select the exact `vop2_data`, which controls window count, VP count, maximum input/output sizes, register maps, supported formats/modifiers, register dumps, feature flags, and operation callbacks. The file also integrates with encoder/connector routing through Rockchip endpoint IDs such as `ROCKCHIP_VOP2_EP_HDMI0`, `ROCKCHIP_VOP2_EP_DP0`, and MIPI/eDP/RGB/LVDS variants.

## Risks

The largest risk is register-table correctness: a wrong offset, bit mask, or `layer_sel_id` silently routes planes or formats incorrectly. The RK3568 global overlay path is race-sensitive because layer and port selection are shared across VPs and take effect on VP-specific vsyncs. Clock-divider calculations for high pixel clocks, YUV420, DP, HDMI, eDP, and MIPI paths can return zero or program invalid rates if mode assumptions change. Alpha programming is subtle because cluster windows and bottom-layer global alpha require different premultiplication and pixel-alpha handling.

## Test/Build Signals

Build coverage comes from compiling the Rockchip DRM driver with VOP2-capable platforms enabled. Runtime signals include successful bind through the `rockchip-vop2` platform driver, correct plane format/modifier exposure, working atomic modesets on RK3566/RK3568/RK3576/RK3588 boards, absence of `drm_err` timeouts from port/layer polling, and correct display output on HDMI/eDP/DP/MIPI/RGB/LVDS paths. Useful diagnostics include the register dump tables and DRM debug output around clock calculations and invalid interface IDs.
