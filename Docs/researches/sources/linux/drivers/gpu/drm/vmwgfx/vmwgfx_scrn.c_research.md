# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_scrn.c

## Purpose
Implements Screen Object display units, the vmwgfx KMS backend between legacy registers and screen targets. It creates/destroys virtual screens, updates them from BO-backed or surface-backed framebuffers, and supports screen-to-framebuffer readback.

## Important APIs/data structures
Key structures include `vmw_screen_object_unit`, `vmw_kms_sou_surface_dirty`, `vmw_kms_sou_readback_blit`, `vmw_kms_sou_bo_blit`, `vmw_kms_sou_dirty_cmd`, and `vmw_kms_sou_define_gmrfb`. Public entry points are `vmw_kms_sou_init_display()`, `vmw_kms_sou_do_surface_dirty()`, `vmw_kms_sou_do_bo_dirty()`, and `vmw_kms_sou_readback()`.

## Control flow
Initialization checks GMR and `SVGA_CAP_SCREEN_OBJECT_2`, creates a display unit per slot, and marks the active display unit as screen-object. Modeset destroys any existing screen and defines a new `SVGAScreenObject` backed by a pinned buffer. Plane updates use the shared `vmw_du_helper_plane_update()` callback contract: BO updates define a GMRFB and blit GMRFB to screen; surface updates emit `SVGA_3D_CMD_BLIT_SURFACE_TO_SCREEN` with bounding-box-relative clips. Readback defines a GMRFB and emits screen-to-GMRFB blits.

## Dependencies
Depends on vmwgfx BO and KMS helpers, VKMS/vblank helpers, DRM atomic/damage/fourcc/vblank headers, SVGA screen object and blit commands, validation contexts, and FIFO command reservation.

## Integration points
This backend is selected when screen-object capabilities are available. It shares common display-unit state from `vmwgfx_kms.h`, uses validation/resource helpers for surface updates, and interacts with BO placement for GMR/VRAM-backed scanout.

## Risks
Screen define/destroy cannot report failures cleanly from all DRM helper callbacks, so errors are logged and best-effort cleanup is used. Surface blit commands rely on correct bounding-box and clip translation; mistakes produce offset or partial-screen corruption.

## Test/build signals
Build coverage is vmwgfx with KMS. Runtime signals include successful screen-object modesets, BO and surface framebuffer damage updates, readback to BO-backed framebuffers, and clean display init failure on devices without GMR or screen-object capability.
