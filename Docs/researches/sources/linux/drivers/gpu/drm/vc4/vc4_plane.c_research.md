# Research: sources/linux/drivers/gpu/drm/vc4/vc4_plane.c

## Purpose
Builds and validates HVS display-list state for DRM planes. It maps DRM formats/modifiers/properties to HVS scaler control words, computes clipping/scaling/load requirements, allocates HVS line-buffer and UPM resources, supports async primary-plane updates, and creates overlay/cursor planes.

## Important APIs/Data Structures
- `hvs_formats[]` and `struct hvs_format`: DRM format to HVS format/pixel-order map, with HVS5-only entries.
- `struct vc4_plane_state`: extended plane state carrying dlist buffer, offsets, scaling state, LBM/UPM handles, load estimates, and async update metadata.
- State hooks: `vc4_plane_duplicate_state()`, `vc4_plane_destroy_state()`, `vc4_plane_reset()`.
- Dlist builders: `vc4_plane_mode_set()` for gen4/5-style HVS and `vc6_plane_mode_set()` for gen6.
- Resource helpers: `vc4_plane_allocate_lbm()`, `vc6_plane_allocate_upm()`, `vc6_plane_free_upm()`.
- Atomic/async hooks: `vc4_plane_atomic_check()`, `vc4_plane_write_dlist()`, `vc4_plane_async_set_fb()`, `vc4_plane_atomic_async_check()`, `vc4_plane_atomic_async_update()`.
- Creation APIs: `vc4_plane_init()` and `vc4_plane_create_additional_planes()`.

## Control Flow
Plane creation exposes supported formats/modifiers and attaches DRM alpha, blend, rotation, color, and zpos properties. Atomic check resets the dlist count, skips disabled planes, builds a generation-specific display list, allocates LBM/UPM if needed, and records bandwidth/HVS load. CRTC flush later calls `vc4_plane_write_dlist()` to copy the prepared dlist to HVS memory. Async checks rebuild a candidate dlist and allow immediate update only when fixed offsets and unchanged non-address words make it safe.

## Dependencies
- DRM atomic, plane, framebuffer, fourcc, GEM DMA, and blend helpers.
- Local `vc4_drv.h` for VC4/HVS state, BO helpers, CRTC margin helpers, and generation constants.
- `vc4_regs.h` for HVS scaler, CSC, LBM, UPM, and display-list fields.
- DRM MM and IDA state in `vc4_hvs` for LBM/UPM allocation.

## Integration Points
- CRTC code consumes `vc4_plane_dlist_size()`, `vc4_plane_write_dlist()`, `needs_bg_fill`, and load estimates during HVS composition.
- Framebuffer BO use counts are managed through `vc4_prepare_fb()` and `vc4_cleanup_fb()` for gen4 helper paths.
- HVS filter memory `mitchell_netravali_filter` is referenced when PPF scaling is emitted.
- Gen6 UPM handles are shared/refcounted across duplicated plane states through `hvs->upm_refcounts`.

## Risks
- Display-list generation is tightly coupled to hardware generation; field differences between VC4, HVS5, VC6C, and VC6D are easy to regress.
- Modifier-specific offset math for linear, T-tiled, SAND, and P030 buffers is sensitive to subsampling, reflection, and fractional source coordinates.
- Async update safety depends on comparing all dlist words except documented mutable offsets.
- LBM/UPM allocation failures reject atomic commits and must be balanced during state destruction or disabled-plane transitions.
- The listed source snapshot shows apparent text anomalies such as an extra brace near `vc4_get_hvs_format()` and a duplicated `else` in `vc4_write_ppf()`, which would be build blockers unless corrected elsewhere.

## Test/Build Signals
- KMS atomic tests should cover format/modifier acceptance, scaling, YUV CSC, rotation/reflection, alpha blend modes, async updates, and disable paths.
- Build signals include successful compilation of generation-specific dlist code and no `FIELD_FIT` warnings for encoded values.
- Runtime debug messages report computed dlist size, LBM allocation size, and allocation failures.
