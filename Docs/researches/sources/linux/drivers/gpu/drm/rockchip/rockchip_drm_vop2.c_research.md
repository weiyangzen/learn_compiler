# Research: sources/linux/drivers/gpu/drm/rockchip/rockchip_drm_vop2.c

## Purpose
`rockchip_drm_vop2.c` implements the newer Rockchip VOP2 display controller. It manages multiple video ports, data-driven hardware windows, per-window regmap fields, atomic plane programming, output-interface muxing through SoC operations, gamma LUT handling, debugfs reporting, interrupts, runtime PM, clocks, GRF/syscon routing, optional RGB encoder creation, and component bind/unbind.

## Important APIs/Data Structures
- `struct vop2` is the controller instance, containing global registers/regmap, GRF regmaps, video ports, clocks, optional HDMI PHY PLLs, overlay locks, shared enable count, and window array.
- `struct vop2_video_port` wraps a DRM CRTC plus per-port DCLK, port ID, active window mask, primary plane, vblank event, and layer budget.
- `struct vop2_win` wraps a DRM plane with per-window data, regmap fields, VP selection, type, and offsets.
- Plane callbacks are `vop2_plane_funcs` and `vop2_plane_helper_funcs`; CRTC callbacks are `vop2_crtc_funcs` and `vop2_crtc_helper_funcs`.
- Format helpers convert DRM formats to VOP2 formats and AFBC formats, determine RB/UV swaps, dither-up, CSC mode, and output swaps.
- `vop2_component_ops` exposes bind/unbind to the Rockchip component framework.

## Control Flow
Binding matches SoC data, allocates `struct vop2`, maps named `vop` and optional `gamma-lut` resources, initializes a cached regmap, sets framebuffer size bounds, initializes per-window regmap fields, acquires GRF/PMU syscons and clocks, requests IRQs, creates CRTCs/planes from OF graph ports, registers per-VP IRQs for RK3576-and-newer, optionally creates an internal RGB encoder, initializes DMA mapping, and enables runtime PM.

Atomic plane check validates scaling, minimum dimensions, max input size, YUV source alignment, Esmart odd-width downscale errata, AFBC alignment, AFBC rotation/mirroring stride restrictions, and unsupported alpha blending with background color. Plane update computes linear or AFBC addresses from Rockchip GEM objects, programs AFBC metadata, mirroring/rotation, format, strides, scaling, CSC, color-key, dither, and window enable fields.

Atomic CRTC enable turns on per-port/global clocks, enables VOP2 once per active controller, configures interface muxing through SoC ops using `rockchip_encoder.crtc_endpoint_id`, sets output mode/swaps/dither/timings/line flags, selects HDMI PHY PLLs when appropriate, writes post-scaler/background configuration, updates gamma, and starts vblank. Flush updates gamma for non-modeset commits, recomputes post config, writes config-done, and queues vblank events. Interrupt handlers clear VP and system IRQs, signal DSP hold-valid, deliver vblank events after config-done clears, and report post-buffer-empty or bus errors.

## Dependencies
- Uses DRM atomic, blend, CRTC, framebuffer, GEM framebuffer, vblank, debugfs, connector/encoder, and color-management helpers.
- Uses Linux regmap, syscon, runtime PM, clocks, OF graph, IRQ, bitfield, iopoll, and debugfs APIs.
- Depends on Rockchip GEM for scanout DMA addresses, Rockchip CRTC/encoder state from `rockchip_drm_drv.h`, VOP scaling helpers from `rockchip_drm_vop.h`, and RGB bridge support from `rockchip_rgb.h`.

## Integration Points
- Encoders set `rockchip_encoder.crtc_endpoint_id`; VOP2 uses it to select HDMI/eDP/DP/MIPI/LVDS/RGB output muxes.
- RGB output is integrated by locating an RGB endpoint and calling `rockchip_rgb_init()`.
- Framebuffers created by the Rockchip GEM/FB stack supply formats, modifiers, pitches, offsets, and `rockchip_gem_object.dma_addr`.
- Debugfs hooks expose summaries and register dumps for DRM minor devices.

## Risks
- Multi-VP operation shares overlay and layer-selection state; missing `ovl_lock` coverage can lead to cross-port register races.
- AFBC programming is hardware-version-sensitive, including RK3568 cluster constraints, RK3588 10bpc AFBC-only formats, and RK3576 payload-offset behavior.
- Gamma LUT ownership differs by generation; non-seamless updates restrict LUT use to one CRTC at a time.
- Clock parent switching to HDMI PHY PLLs depends on endpoint IDs and available optional clocks; failed parent changes degrade mode accuracy.
- Layer budgeting is evenly distributed over active VPs and may reject otherwise possible plane assignments if the static `nlayers` count is exceeded.

## Test/Build Signals
- Build coverage must include SoC data matching `vop2_data`, reg-field counts, and operation callbacks.
- Runtime tests should cover multiple active video ports, all output endpoint types, AFBC and linear planes, rotation/mirroring, YUV/RGB CSC, background color, alpha/blend modes, gamma LUT updates, HDMI PLL clocking, debugfs reads, suspend/resume, and RK3576 per-VP IRQs.
- Hardware logs for post-buffer-empty, bus-error IRQ, gamma-LUT conflicts, invalid AFBC alignment, and missing primary planes are important failure signals.
