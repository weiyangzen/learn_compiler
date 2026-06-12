# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_stdu.c

## Purpose
This file implements the Screen Target Display Unit path for vmwgfx KMS. It creates virtual CRTCs/connectors/encoders, binds guest-backed surfaces to SVGA screen targets, updates dirty regions, handles buffer-object and surface-backed framebuffers, and integrates the virtual vblank/CRC support from `vmwgfx_vkms`.

## Important APIs/data structures
`struct vmw_screen_target_display_unit` extends `struct vmw_display_unit` with the active display surface, framebuffer content type, display dimensions, definition state, and bytes-per-pixel for CPU blits. `enum stdu_content_type` distinguishes direct surface display, separate surface staging, and separate BO staging. `struct vmw_stdu_dirty` is the dirty-region closure used by `vmw_kms_helper_dirty()`. Public entry points include `vmw_kms_stdu_readback()`, `vmw_kms_stdu_surface_dirty()`, and `vmw_kms_stdu_init_display()`.

## Control flow
Modesets call `vmw_stdu_crtc_mode_set_nofb()`, which destroys any previous screen target, enables SVGA, and defines a new target at the connector topology position. Plane preparation chooses whether the framebuffer can be displayed directly or needs an intermediate surface; it may allocate and pin a GB surface. Atomic plane update binds the display surface to the screen target, then updates content through either CPU BO blit plus `UPDATE_GB_IMAGE` or SVGA surface copy plus screen-target update. Disable paths blank and usually destroy the screen target. Initialization creates primary/cursor planes, connector, encoder, CRTC, helpers, and properties for each display unit.

## Dependencies
The file depends on DRM atomic helpers, damage helpers, vblank hooks, vmwgfx BO/resource/surface helpers, `vmw_surface_cache`, validation helpers, SVGA3D screen-target commands, and `vmwgfx_vkms` for vblank and CRC callbacks.

## Integration points
KMS mode configuration calls `vmw_kms_stdu_init_display()` when MOB and GBOBJECT capabilities are present. `vmw_stdu_crtc_funcs`, plane funcs, connector funcs, and helper funcs connect into DRM core. Dirty/update helpers integrate with `vmw_du_helper_plane_update()` and `vmw_kms_helper_validation_finish()`. CRC surface tracking is passed to `vmw_vkms_set_crc_surface()` during atomic flush.

## Risks
Screen-target lifetime depends on correct ordering of bind, update, destroy, and wait commands. BO-backed scanout relies on CPU blit correctness and pitch/offset calculations. Mode validation must account for renderer tile over-allocation and MOB limits. The VKMS lock interaction is sensitive because atomic commit paths include non-atomic vmwgfx validation work.

## Test/build signals
Build signals include vmwgfx KMS compilation with DRM atomic helpers and VKMS hooks. Runtime signals include successful virtual connector creation, modeset on topology changes, page flips, dirty updates for BO and surface framebuffers, dumb-buffer scanout, vblank enable/disable, CRC capture, and readback correctness.
