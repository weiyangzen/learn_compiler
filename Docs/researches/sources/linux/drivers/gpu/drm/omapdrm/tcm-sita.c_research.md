# Research: sources/linux/drivers/gpu/drm/omapdrm/tcm-sita.c

## Purpose
Implements SiTA, a simple TILER container manager allocator that reserves and frees 1D or 2D slot areas inside a bitmap-backed container.

## Important APIs/data structures
- Uses `struct tcm` and `struct tcm_area` from `tcm.h`.
- `sita_init()` allocates and initializes a `struct tcm` with SiTA function pointers.
- Internal helpers include `r2l_b2t_1d()` for right-to-left/bottom-to-top 1D allocation, `l2r_t2b()` for left-to-right/top-to-bottom 2D allocation, `free_slots()`, `sita_reserve_1d()`, `sita_reserve_2d()`, `sita_free()`, and `sita_deinit()`.
- A static `mask[8]` is used for row-intersection checks in the 2D search.

## Control flow
- `sita_init()` validates dimensions, allocates one object containing the manager and bitmap storage, initializes dimensions, operation callbacks, lock, bitmap, and map size.
- 1D reservation locks the manager, searches from the end of the bitmap for a contiguous free range, marks it used, converts the resulting linear position to area coordinates, and unlocks.
- 2D reservation locks the manager, searches zero areas respecting alignment or page-offset requirements, skips row-overlapping candidates, verifies each subsequent row against a generated mask, marks all rows on success, fills area coordinates, and unlocks.
- Free computes linear start and dimensions from the area, clears the corresponding bitmap bits under lock, and returns success.
- Deinit frees the combined manager allocation.

## Dependencies
Uses Linux bitmap, spinlock, slab, errno, module/init includes, and the TCM interface in `tcm.h`.

## Integration points
TILER/DMM code can call `sita_init()` through the TCM abstraction and then reserve/free areas via inline `tcm_reserve_1d()`, `tcm_reserve_2d()`, and `tcm_free()`. GEM user-GART and scanout mappings indirectly depend on this allocator when TILER blocks are reserved.

## Risks
The static `mask[8]` means 2D allocation assumes a bounded row mask shape; wider containers need review. `l2r_t2b()` contains FIXME/TODO notes for `slots_per_band > stride` and overlapping 4K boundaries. The 2D row index calculation uses `i * 8` longs, which is coupled to expected slot stride/word layout. The allocator does not validate areas on free beyond caller-provided data.

## Test/build signals
Build coverage comes from OMAP DRM/TILER configurations. Runtime signals include successful mixed 1D/2D reservations, correct coordinate reporting, no overlapping allocations under concurrent callers, proper free/reuse behavior, and failure with `-ENOMEM` when the bitmap is exhausted.
