# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_crtc.c

## Purpose
This file implements the Exynos DRM CRTC wrapper used by display controller drivers. It adapts per-engine `exynos_drm_crtc_ops` callbacks to DRM atomic helper callbacks, vblank callbacks, event delivery, and encoder routing.

## Important APIs/data structures
- `exynos_drm_crtc_create()` allocates `struct exynos_drm_crtc`, initializes a DRM CRTC with a primary plane, stores output type, ops, and private context, then adds helper callbacks.
- `exynos_drm_crtc_get_by_type()` searches the DRM device CRTC list for an Exynos CRTC with a matching `enum exynos_drm_output_type`.
- `exynos_drm_set_possible_crtcs()` assigns `encoder->possible_crtcs` for an encoder targeting a given Exynos output type.
- `exynos_crtc_handle_event()` arms a pending page-flip event against the next vblank.
- `exynos_drm_crtc_te_handler()` forwards MIPI DSI TE events to the controller-specific CRTC callback.

## Control flow
Atomic enable calls the hardware `atomic_enable` op, then turns DRM vblank accounting on. Atomic disable turns vblank off first, calls the hardware disable op, and sends any pending event immediately when the CRTC is inactive. Atomic check/begin/flush/mode validation/mode fixup are thin dispatchers into optional hardware callbacks. CRTC creation initializes with `drm_crtc_init_with_planes()` and cleans up both CRTC and supplied plane if initialization fails.

## Dependencies
The file depends on DRM atomic, helper, encoder, probe helper, and vblank APIs. It also depends on local `exynos_drm_drv.h` for the CRTC wrapper and callback table, and `exynos_drm_plane.h` because the primary plane is supplied by Exynos plane setup code.

## Integration points
FIMD and DECON-style display engines provide `exynos_drm_crtc_ops` and call `exynos_drm_crtc_create()` during component bind. DSI and DPI code use `exynos_drm_set_possible_crtcs()` to wire encoders to LCD CRTCs. DSI TE interrupt handling flows through `exynos_drm_crtc_te_handler()` into the active CRTC's `te_handler`.

## Risks
The code assumes `exynos_crtc->ops` is valid after CRTC creation; a missing ops table would crash most helper callbacks. `exynos_crtc_handle_event()` calls `drm_crtc_vblank_get()` and warns on failure but still arms the event, so broken vblank enable paths can surface as lost or delayed events. The error path destroys the supplied plane, so callers must not reuse that plane after failed CRTC creation.

## Test/build signals
Build coverage comes from `CONFIG_DRM_EXYNOS` and any controller driver that calls CRTC creation. Runtime signals include successful atomic modesets, vblank enable/disable callbacks, page-flip event delivery, and TE-driven updates for command-mode panels.
