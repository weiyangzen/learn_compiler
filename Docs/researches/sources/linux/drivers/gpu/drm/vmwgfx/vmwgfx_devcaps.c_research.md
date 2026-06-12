# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_devcaps.c

## Purpose
`vmwgfx_devcaps.c` caches and exports SVGA3D device capabilities. It reads device caps into `vmw_private::devcaps` for guest-backed devices, reports the appropriate exported data size for userspace, and copies either raw guest-backed caps, a legacy-compatible cap record, or FIFO 3D caps depending on device mode and userspace awareness.

## Important APIs and Data Structures
- `struct svga_3d_compat_cap` is a compatibility wrapper containing an `SVGA3dFifoCapsRecordHeader` followed by `SVGA3dFifoCapPair` entries.
- `vmw_devcaps_create()` allocates and fills `vmw->devcaps` when `SVGA_CAP_GBOBJECTS` is present.
- `vmw_devcaps_destroy()` frees the cached capability array and nulls the pointer.
- `vmw_devcaps_size()` returns the byte count expected by the `GET_3D_CAP` path for guest-backed aware, guest-backed legacy-compatible, FIFO-backed, or unsupported devices.
- `vmw_devcaps_copy()` copies the selected capability representation into a caller-provided destination.
- `vmw_mask_legacy_multisample()` hides deprecated multisample data for compatibility with older userspace behavior.

## Control Flow
During driver load, `vmw_devcaps_create()` checks for guest-backed objects. If available, it allocates an array of `SVGA3D_DEVCAP_MAX` `uint32_t` values, writes each devcap index to `SVGA_REG_DEV_CAP`, and reads the corresponding value back into the cache. Later, callers ask `vmw_devcaps_size()` for a userspace-visible size and then call `vmw_devcaps_copy()` to populate the response. Guest-backed aware clients receive the raw cached array. Guest-backed unaware clients receive a synthetic FIFO-style record built by `vmw_fill_compat_cap()`. Non-guest-backed devices copy the legacy FIFO caps range from `vmw->fifo_mem`.

## Dependencies
This file depends on `vmwgfx_devcaps.h`, `vmwgfx_drv.h`, Linux `vzalloc`/`vfree`, SVGA register constants, SVGA3D devcap constants, and `vmw_read()`/`vmw_write()` register accessors. It assumes `vmw_private::capabilities`, `fifo_mem`, and `devcaps` are initialized according to the main driver load path.

## Integration Points
`vmwgfx_drv.c` calls `vmw_devcaps_create()` during driver load after TTM VRAM manager setup and before GMR/MOB capability decisions that use devcaps. It calls `vmw_devcaps_destroy()` on load failure and unload. The ioctl path declared in `vmwgfx_drv.h` uses `vmw_devcaps_size()` and `vmw_devcaps_copy()` to service userspace 3D capability queries.

## Risks
- `vmw_devcaps_copy()` trusts `dst_size` in the guest-backed aware and FIFO-copy cases; callers must pass the size reported by `vmw_devcaps_size()` or otherwise ensure destination/source bounds.
- `vmw_devcap_get()` in the header directly indexes `vmw->devcaps`; callers must only request valid devcap indices after successful creation.
- Compatibility size for guest-backed unaware clients includes `sizeof(struct svga_3d_compat_cap) + sizeof(uint32_t)`, which is larger than the filled cap payload; callers must understand the legacy ABI shape.
- If `SVGA_CAP_GBOBJECTS` is absent and `fifo_mem` is unavailable, copy fails with `-EINVAL`, so callers need fallback behavior.

## Test and Build Signals
Build coverage should catch SVGA3D type or register constant mismatches. Runtime signals include `GET_3D_CAP` from guest-backed aware and unaware clients, non-guest-backed FIFO capability export, and module load/unload leak checks. Shader model selection in `vmwgfx_drv.c` also exercises cached devcap reads for DX, SM4.1, SM5, and GL43 support.
