# Research: sources/linux/lib/iommu-helper.c

## Purpose
This file provides a small bitmap allocator helper for IOMMU aperture or address-space management. It finds and marks a free run of bits while avoiding spans across a configured boundary.

## Important APIs and Data Structures
- `iommu_area_alloc()` searches an `unsigned long *map` bitmap for `nr` free bits.
- Inputs include total bitmap size, search start, address shift, boundary size, and alignment mask.
- It uses `bitmap_find_next_zero_area()`, `bitmap_set()`, `iommu_is_span_boundary()`, and `ALIGN()`.

## Control Flow
The function subtracts one from `size` to avoid allocating the last limit element. It searches from `start` for a zero area that satisfies `align_mask`. If the candidate crosses the IOMMU boundary, it advances `start` to the next aligned boundary and retries. Otherwise it marks the bitmap range and returns the index. If no range is found, it returns `(unsigned long)-1`.

## Dependencies
The implementation depends on `<linux/bitmap.h>` and `<linux/iommu-helper.h>`. Boundary logic is delegated to `iommu_is_span_boundary()` from the IOMMU helper interface.

## Integration Points
IOMMU mapping code can use this helper to allocate address ranges from a shared bitmap. The returned index is an abstract bitmap position; callers convert it to an I/O virtual address using their own shift and aperture rules.

## Risks
The function mutates the bitmap as soon as a candidate is accepted and performs no locking; callers must serialize concurrent allocation. Returning `-1` in an unsigned type requires callers to compare against that sentinel correctly. Boundary and shift parameters must match the IOMMU address geometry or the allocator may reject valid ranges or allocate invalid spans.

## Test/Build Signals
There are no local tests. Build coverage is signaled by any configuration compiling `linux/iommu-helper.h` users. Runtime correctness is normally observed through IOMMU map allocation success and boundary-respecting DMA behavior.
