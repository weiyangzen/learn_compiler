# Research: sources/linux/drivers/gpu/drm/rockchip/rockchip_drm_drv.h

## Purpose
`rockchip_drm_drv.h` is the shared Rockchip DRM driver contract for display controller, encoder, DMA/IOMMU, and subdriver integration. It centralizes Rockchip-specific CRTC state, output mode constants, global private DRM memory-management state, and platform-driver/component declarations used by the Rockchip DRM display stack.

## Important APIs/Data Structures
- Output mode constants such as `ROCKCHIP_OUT_MODE_P888`, `ROCKCHIP_OUT_MODE_YUV420`, and `ROCKCHIP_OUT_MODE_AAAA` encode the VOP/VOP2 output bus format selected by encoders.
- `ROCKCHIP_OUTPUT_DSI_DUAL` is an output flag consumed by DSI/VOP paths for dual-channel operation.
- `struct rockchip_crtc_state` extends `drm_crtc_state` with Rockchip display-output fields: connector/output type, output mode, bits per component, flags, AFBC enablement, YUV overlay state, bus format/flags, and colorspace.
- `struct rockchip_drm_private` stores the optional IOMMU domain/device plus `drm_mm` allocator and mutex used by GEM IOVA allocation.
- `struct rockchip_encoder` wraps `drm_encoder` and records `crtc_endpoint_id`, linking a DRM encoder to a VOP2 endpoint.
- Prototypes cover DMA attach/detach/init, vactive-end waiting, encoder endpoint selection, and endpoint subdriver filtering.

## Control Flow
This header does not implement runtime control flow, but it defines the state passed through Rockchip atomic modesetting. Encoders populate `rockchip_crtc_state` during `atomic_check`, VOP/VOP2 consume that state during CRTC enable/update, and GEM memory code uses `rockchip_drm_private` to choose either IOMMU-backed or DMA-contiguous allocation paths.

## Dependencies
- Depends on DRM atomic/GEM declarations, Linux component framework, I2C, modules, `BIT`, and `drm_mm` users through included DRM headers.
- Forward-declares DRM and IOMMU types to keep this header lightweight.
- Exposes platform-driver symbols for display subdrivers such as VOP, VOP2, LVDS, HDMI, DP, and DSI.

## Integration Points
- `to_rockchip_crtc_state()` is used by encoder and display-controller atomic code to access Rockchip-specific CRTC state.
- `to_rockchip_encoder()` is used by VOP2 to recover endpoint routing metadata from active encoders.
- `rockchip_drm_wait_vact_end()` is exported from the VOP implementation for clients that need to synchronize with the end of active scanout.
- DMA helpers are consumed by GEM/VOP/VOP2 paths when attaching devices to the shared Rockchip DRM mapping.

## Risks
- Output-mode constants are hardware ABI-like values; mismatches with VOP/VOP2 register definitions can silently produce wrong bus width or color output.
- `rockchip_crtc_state` is shared between legacy VOP, VOP2, RGB, and LVDS paths, so new fields must be initialized and consumed consistently.
- `ROCKCHIP_MAX_*` constants can become limiting if hardware grows beyond the assumed CRTC/connector/framebuffer-plane counts.

## Test/Build Signals
- Compile coverage comes from Rockchip DRM builds that include the VOP/VOP2, RGB, LVDS, and GEM files.
- Atomic modeset tests should verify that encoder `atomic_check` fields in `rockchip_crtc_state` are reflected in VOP/VOP2 register programming.
- IOMMU and non-IOMMU systems both exercise `rockchip_drm_private` through GEM allocation/import and scanout.
