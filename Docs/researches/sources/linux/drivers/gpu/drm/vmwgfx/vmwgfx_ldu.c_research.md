# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_ldu.c

## Purpose
Implements the legacy display-unit backend for the old SVGA register display path. It creates virtual DRM display units, pins the scanout framebuffer at the start of VRAM, writes legacy display topology registers, and emits `SVGA_CMD_UPDATE` dirty commands.

## Important APIs/data structures
The core private types are `vmw_legacy_display` and `vmw_legacy_display_unit`. Public entry points are `vmw_kms_ldu_init_display()` and `vmw_kms_ldu_close_display()`. Key helpers include `vmw_ldu_commit_list()`, `vmw_ldu_fb_pin()`, `vmw_ldu_fb_unpin()`, `vmw_ldu_add_active()`, `vmw_ldu_del_active()`, and `vmw_kms_ldu_do_bo_dirty()`.

## Control flow
Initialization allocates `ldu_priv`, creates one or more DRM connector/encoder/CRTC/primary-plane bundles, attaches implicit placement properties, marks `active_display_unit` as legacy, and resets mode config. Atomic plane updates add or remove an LDU from the active list, pin/unpin the shared scanout framebuffer, pause overlays while moving scanout memory, then commit SVGA registers for the current topology. Dirty handling reserves FIFO space and emits one update command per clip.

## Dependencies
Depends on vmwgfx BO helpers, KMS declarations, VKMS/vblank helpers, DRM atomic helpers, DRM FourCC formats, SVGA register writes, FIFO command reservation, and overlay pause/resume support.

## Integration points
Used when the device lacks newer screen-object or screen-target display units. It shares common DRM state helpers from `vmwgfx_kms.h`, relies on `vmwgfx_overlay.c` while moving scanout buffers, and calls `vmw_kms_write_svga()`/`vmw_write()` to program the virtual hardware.

## Risks
The legacy path assumes one pinned scanout framebuffer across active LDUs and uses `BUG_ON()` for internal consistency. Pinning failures are warned but not always propagated when adding an active display, so degraded scanout placement can be hard to recover from.

## Test/build signals
Build coverage comes from the vmwgfx module. Runtime signals include successful modeset on legacy SVGA display, correct multimon topology register writes, no leaked active units at close, and visible updates after framebuffer dirty clips.
