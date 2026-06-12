# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_blit.c

## Purpose
`vmwgfx_blit.c` implements CPU-side buffer-object blits and optional difference tracking. It can copy rectangular regions between vmwgfx BOs without full vmalloc mappings and can compute the minimal modified bounding rectangle for dirty tracking.

## Important APIs/Data Structures
- Generated `vmw_find_first_diff_*()` and `vmw_find_last_diff_*()` helpers compare memory at u8/u16/u32 and, on 64-bit builds, u64 widths.
- `vmw_memcpy()` is a plain copy callback compatible with `struct vmw_diff_cpy`.
- `vmw_diff_memcpy()` copies only the detected changed span on a line and updates `diff->rect`.
- `struct vmw_bo_blit_line_data` caches mapped source/destination pages, protections, page arrays, and the diff-copy closure.
- `vmw_bo_cpu_blit()` is the exported BO-to-BO CPU blit entry point.

## Control Flow
The diff-copy path aligns comparisons, finds the first changed unit, adjusts the dirty rectangle, finds the last changed unit, then copies only that span. `vmw_bo_cpu_blit()` verifies source and destination are distinct and reserved or pinned, populates TTM pages, handles imported/external BOs through dma-buf vmap, or otherwise builds page arrays from TTM pages/scatterlists. It then iterates rows, mapping source/destination pages with `kmap_atomic_prot()` as offsets cross page boundaries and calling the configured copy function.

## Dependencies
The file depends on `vmwgfx_drv.h`, `vmwgfx_bo.h`, TTM TT/page state, DRM PRIME scatterlist conversion, dma-buf vmap helpers, highmem atomic mapping, and `struct vmw_diff_cpy` from the broader vmwgfx driver headers.

## Integration Points
Surface update, dirty tracking, and dumb-buffer or CPU upload paths can supply either `vmw_memcpy()` or `vmw_diff_memcpy()` through `vmw_diff_cpy`. Imported GEM/dma-buf objects are handled by `map_external()` and `unmap_external()` instead of direct TTM page walking.

## Risks
The function warns and rejects same-source/destination blits, but callers must still validate offsets, strides, width, and height against BO sizes. Difference tracking requires `n` to be aligned to `diff->cpp`; otherwise it warns and skips the copy. External BO copy uses whole-area memcpy behavior and computes a dirty rect directly. Atomic page mapping paths must always unmap on errors to avoid leaked mappings. The source snapshot contains a duplicated comment terminator near `vmw_adjust_rect()`, which is a build concern.

## Test/Build Signals
Tests should cover equal buffers, first/last-byte differences, multi-page lines, different strides, imported BOs, scatter-gather page arrays, and invalid page-boundary calculations. Build coverage should include both 32-bit and 64-bit configurations because the u64 diff helpers are conditional.
