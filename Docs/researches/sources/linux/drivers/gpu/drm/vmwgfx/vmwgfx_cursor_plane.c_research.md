# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_cursor_plane.c

## Purpose
`vmwgfx_cursor_plane.c` implements vmwgfx cursor-plane behavior for DRM atomic KMS. It handles cursor image upload, cursor position programming, legacy cursor snooping for old userspace, MOB-backed cursor updates for newer virtual devices, cursor buffer lifetime management, and the cursor bypass ioctl hotspot override.

## Important APIs and Data Structures
- `vmw_cursor_plane_prepare_fb()` references and maps the framebuffer user object, chooses a cursor update mode, pins/validates buffers, and prepares cursor MOB storage when needed.
- `vmw_cursor_plane_atomic_check()` validates atomic cursor-plane state with DRM helpers and enforces the legacy snooper's 64x64 ARGB cursor shape.
- `vmw_cursor_plane_atomic_update()` uploads the cursor image according to the prepared update type and then programs the cursor position.
- `vmw_cursor_plane_cleanup_fb()` unmaps/unpins cursor resources, returns cursor MOBs to the plane-local cache, and drops user-object references.
- `vmw_kms_cursor_snoop()` copies legacy surface DMA traffic into `struct vmw_surface::snooper.image` and increments the snooper generation id.
- `vmw_cursor_snooper_create()` allocates the legacy 64x64 ARGB snooper image when a non-atomic scanout surface matches cursor requirements.
- `struct vmw_cursor_plane` owns a `struct drm_plane` plus a three-entry cursor MOB reuse cache.
- `struct vmw_plane_state` is expected to contain `cursor.update_type`, `cursor.mob`, legacy hotspot/id state, and the current `vmw_user_object`.

## Control Flow
Atomic prepare first refreshes `vps->uo` from the new framebuffer. It then calls `vmw_cursor_update_type()` to classify the update as legacy snooper, cursor MOB, guest-backed FIFO-only, or no-op. Legacy updates compare `surface->snooper.id` against the cached legacy id; unchanged images are demoted to `VMW_CURSOR_UPDATE_NONE`. MOB and guest-backed paths reserve, validate, pin, and map the backing BO, then compare plane geometry, hotspot, framebuffer identity, and dirty state to skip unchanged uploads.

For MOB updates, `vmw_cursor_mob_get()` checks device cursor limits, reuses a cached MOB when large enough, or allocates a new MOB and fences creation before use. `vmw_cursor_mob_map()` maps it before update. During atomic update, `vmw_cursor_update_mob()` fills an `SVGAGBCursorHeader`, copies image pixels behind the header, writes `SVGA_REG_CURSOR_MOBID`, and unmaps both source and MOB. GB-only updates use `SVGA_CMD_DEFINE_ALPHA_CURSOR` through the FIFO. Legacy updates send the snooped surface image through the same define-cursor command when the snooper id changes.

Position programming is common across update types. `vmw_cursor_update_position()` uses extra cursor registers when available, otherwise Cursor Bypass 3 FIFO registers if enabled, and otherwise legacy cursor registers. It is serialized with `dev_priv->cursor_lock`.

## Dependencies
This file depends on DRM atomic plane helpers, vmwgfx KMS plane state conventions, vmwgfx BO mapping and dirty tracking helpers, TTM reservation/pinning, SVGA FIFO command submission, SVGA cursor register definitions, and surface metadata/descriptors. It includes `vmwgfx_cursor_plane.h`, `vmwgfx_bo.h`, `vmwgfx_drv.h`, `vmwgfx_kms.h`, `vmwgfx_resource_priv.h`, and `vmw_surface_cache.h`.

## Integration Points
The atomic KMS plane hooks declared in the header are installed by vmwgfx KMS setup code outside this file. Surface creation can call `vmw_cursor_snooper_create()` to attach `snooper.image` to compatible legacy cursor surfaces, and command validation can call `vmw_kms_cursor_snoop()` when DMA writes target such a surface. The driver-level `VMW_CURSOR_BYPASS` ioctl is wired in `vmwgfx_drv.c` and implemented here by updating cursor legacy hotspot fields on one or all CRTCs.

## Risks
- Several error returns from `ttm_bo_validate()`, cursor MOB allocation, and cursor MOB mapping are collapsed or ignored in prepare, which can cause a later update to become a no-op or rely on a missing mapping.
- `vmw_send_define_cursor_cmd()` intentionally swallows FIFO reserve failures to avoid blocking atomic resource preparation, so cursor image updates can be dropped.
- The legacy snooper handles only page-aligned, one-box, face 0, mip 0, mostly origin-aligned DMA copies; other DMA layouts log errors and leave the cached cursor stale.
- Cursor MOB cache replacement is size-based and tiny; unusual cursor-size churn can allocate and destroy MOBs repeatedly.
- Hotspot math combines legacy bypass hotspot with DRM plane hotspot, so regressions here can produce visually offset cursors even when image upload succeeds.

## Test and Build Signals
Build coverage should compile this file with DRM, TTM, and SVGA headers and catch mismatched cursor header or plane-state definitions. Runtime signals include atomic cursor enable/disable, cursor movement on SVGA2 and SVGA3, legacy non-atomic cursor surfaces, guest-backed cursors without `SVGA_CAP2_CURSOR_MOB`, MOB cursors with `SVGA_CAP2_CURSOR_MOB`, dirty BO cursor updates, and the `VMW_CURSOR_BYPASS` ioctl. Useful failure signals are DRM warnings for invalid legacy cursor dimensions, snooper DMA errors, FIFO reserve failures, and missing or stale cursor images after atomic commits.
