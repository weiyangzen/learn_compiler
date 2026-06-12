# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_kms.h

## Purpose
Defines the shared KMS display-unit interface for vmwgfx. It provides the common DRM CRTC/encoder/connector/plane state wrappers and the helper callback contracts used by legacy display units, screen objects, and screen targets.

## Important APIs/data structures
Important structures are `vmw_display_unit`, `vmw_framebuffer`, `vmw_framebuffer_surface`, `vmw_framebuffer_bo`, `vmw_plane_state`, `vmw_connector_state`, `vmw_du_update_plane`, and `vmw_kms_dirty`. The header declares display entry points such as `vmw_kms_ldu_init_display()`, `vmw_kms_sou_init_display()`, `vmw_kms_stdu_init_display()`, dirty/readback helpers, atomic state helpers, and `vmw_du_helper_plane_update()`.

## Control flow
Display backends allocate a `vmw_display_unit`, wire it into DRM mode objects, and then use `vmw_kms_helper_dirty()` or `vmw_du_helper_plane_update()` to translate framebuffer damage into FIFO commands. Plane update callbacks calculate command size, optionally prepare resources, emit per-clip commands, and finish with backend-specific post-clip commands.

## Dependencies
Includes `vmwgfx_cursor_plane.h`, `vmwgfx_drv.h`, and DRM framebuffer, encoder, and probe-helper headers. Most declarations depend on vmwgfx resource, BO, validation, fence, and cursor-plane types.

## Integration points
This header is the common contract between `vmwgfx_kms.c`, `vmwgfx_ldu.c`, `vmwgfx_scrn.c`, `vmwgfx_stdu.c`, cursor-plane code, and framebuffer creation/readback paths. It also bridges DRM atomic state to vmwgfx-specific resource pinning and damage upload.

## Risks
The callback-based update API assumes every backend reports exact FIFO sizes and advances command pointers consistently. The framebuffer wrapper uses a boolean discriminator for BO versus surface-backed framebuffers, so callers must use the matching container macro.

## Test/build signals
Compile coverage comes from the vmwgfx DRM driver. Runtime signals are successful KMS initialization for legacy, screen-object, and screen-target display units plus correct atomic modesets, dirty updates, readback, and cursor behavior.
