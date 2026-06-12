# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_kms.c

## Purpose

`vmwgfx_kms.c` implements the shared vmwgfx kernel modesetting core. It provides display-unit initialization/cleanup helpers, DRM atomic state allocation/checking, framebuffer creation for surface-backed and BO-backed objects, topology validation and layout updates, present/readback dispatch, dirty/plane-update helpers, suspend/resume support, connector mode probing, and small user-object utilities used by KMS paths.

## Important APIs/data structures

- Display-unit helpers operate on `struct vmw_display_unit`, `struct vmw_plane_state`, `struct vmw_crtc_state`, and `struct vmw_connector_state`.
- Framebuffer wrappers include `struct vmw_framebuffer`, `struct vmw_framebuffer_surface`, and `struct vmw_framebuffer_bo`.
- `vmw_kms_funcs` supplies DRM mode config callbacks: `.fb_create`, `.atomic_check`, and `.atomic_commit`.
- `vmw_mode_config_helpers` supplies the atomic commit tail, which flushes VKMS CRC work when enabled.
- Public functions include `vmw_kms_init()`, `vmw_kms_close()`, `vmw_kms_present()`, `vmw_kms_readback()`, `vmw_kms_update_layout_ioctl()`, `vmw_kms_helper_dirty()`, `vmw_kms_helper_validation_finish()`, `vmw_du_helper_plane_update()`, connector mode helpers, and `vmw_user_object_*()` helpers.

## Control flow

Initialization calls `drm_mode_config_init()`, installs vmwgfx mode-config callbacks, sets dimensions/depth from device limits, creates suggested-offset and hotplug-mode-update properties, then tries display backends in order: screen target, screen object, and legacy fallback. Cleanup tears down mode config and closes legacy display state when needed.

Framebuffer creation starts in `vmw_kms_fb_create()`. It looks up the userspace handle as a `vmw_user_object`, validates surface dimensions against texture limits, constructs either a surface framebuffer or BO framebuffer, drops the lookup reference, and installs dirty tracking for the backing BO and coherent surface when applicable. Surface framebuffers require non-legacy display, supported pixel format/modifier, scanout surface metadata, one mip level, one size, enough width/height, and depth 1. BO framebuffers require enough storage for `height * pitch` and a supported format.

Atomic checking first delegates to `drm_atomic_helper_check()`, then verifies implicit display units all scan out from the same framebuffer, detects whether a modeset is needed, and validates topology memory limits if so. Topology checking builds per-CRTC rectangles from display-unit GUI positions and mode sizes, rejects enabling display units marked inactive, updates connector GUI coordinates in connector state, and enforces combined-pixel and bounding-box memory limits.

Present and readback dispatch by active display backend. `vmw_kms_present()` calls STDU or SOU dirty helpers and flushes commands. `vmw_kms_readback()` calls the corresponding readback helper for screen-object or screen-target backends. `vmw_kms_update_layout_ioctl()` copies userspace rectangles, converts them to `drm_rect`, validates overflow, bounds, and display memory, then updates display-unit preferred sizes, positions, connector status, suggested offset properties, and emits a hotplug event.

Dirty and plane-update helpers build display backend command streams. `vmw_kms_helper_dirty()` filters clips against active display units and invokes backend-provided clip/commit callbacks. `vmw_du_helper_plane_update()` validates the framebuffer backing object/resource, reserves FIFO space based on damaged clips, emits backend callback command chunks, commits the command size, and finishes validation with an optional fence.

## Dependencies

The file depends on `vmwgfx_kms.h`, `vmwgfx_bo.h`, `vmwgfx_resource_priv.h`, `vmwgfx_vkms.h`, and `vmw_surface_cache.h`. It uses DRM atomic helpers, damage helpers, framebuffer helpers, connector/property/sysfs helpers, EDID/mode helpers, TTM reservation through vmwgfx validation, SVGA register writes, and backend-specific LDU/SOU/STDU functions declared elsewhere.

## Integration points

- `vmwgfx_ioctl.c` present and present-readback ioctls call `vmw_kms_present()` and `vmw_kms_readback()`.
- DRM core calls the mode-config callbacks, framebuffer funcs, connector funcs, CRTC/plane/connector state hooks, and atomic commit helpers.
- Execbuf and resource code interact through KMS cursor snooping, fence creation, BO dirty tracking, and validation finish.
- Display backend files provide STDU/SOU/LDU initialization, dirty, readback, and plane update callbacks.
- Userspace layout tools reach `vmw_kms_update_layout_ioctl()` and receive hotplug/mode property updates.

## Risks

Framebuffer creation is ABI-sensitive because a single userspace handle can resolve to a BO, a surface, or a BO-backed dumb surface. Reference balancing between `vmw_user_object_lookup()`, framebuffer ownership, dirty tracking, and destroy callbacks is critical. Atomic topology validation must match device memory limits and implicit-placement rules; accepting invalid layouts can exceed virtual SVGA limits, while over-rejection breaks multi-monitor userspace. Dirty helper clip translation mixes framebuffer, destination, and CRTC coordinate spaces, so off-by-one or signedness mistakes can corrupt updates or reserve the wrong FIFO size. Plane update protects against reserve/submit size mismatch by committing zero on overflow, which is a visible failure mode to watch.

## Test/build signals

Build signals include successful compilation with DRM atomic, damage, framebuffer, sysfs, and vmwgfx display backend helpers. Runtime signals include framebuffer creation for BO and scanout surface handles, atomic modesets across LDU/SOU/STDU backends, layout ioctl hotplug events, present/readback clips on active outputs, dirtyfb updates, suspend/resume state restoration, connector mode probing within texture/STDU limits, and clean cleanup of framebuffer dirty tracking and user-object references.
