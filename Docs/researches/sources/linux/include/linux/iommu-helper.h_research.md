# Research: sources/linux/include/linux/iommu-helper.h

## Purpose
This header provides small helper functions for IOMMU bitmap allocation and page-count calculations. It supports legacy and generic IOMMU allocators that manage DMA address space as indexed maps.

## Important APIs/Data Structures
`iommu_device_max_index()` clamps a device-visible range by DMA mask and offset. `iommu_is_span_boundary()` detects whether an allocation crosses a boundary window. `iommu_area_alloc()` is the external allocator over a bitmap. `iommu_num_pages()` calculates how many I/O pages are needed to cover an address and length with an arbitrary I/O page size.

## Control Flow
Callers compute allowable index ranges and boundary constraints, then call `iommu_area_alloc()` to find a suitable bitmap area. Span boundary checking asserts that the boundary size is a power of two and tests whether `index + nr` crosses the wrapped boundary. Page count calculation folds the initial address offset into the length and rounds up.

## Dependencies
The header depends on bug assertions, log2/power-of-two helpers, math helpers, and basic Linux types.

## Integration Points
IOMMU address allocators use these helpers to honor DMA masks, segment boundary limits, alignment, and I/O page granularity. The external `iommu_area_alloc()` likely integrates with bitmap allocation state managed elsewhere.

## Risks
`iommu_is_span_boundary()` invokes `BUG_ON()` for non-power-of-two boundaries, so invalid input is fatal. Arithmetic around `size + offset` and DMA masks must be considered for overflow by callers. The helpers operate on indexes/pages, not bytes, except where explicitly documented.

## Test/Build Signals
Build coverage is straightforward. Unit-style tests should cover DMA mask clamping, boundary crossing and non-crossing allocations, unaligned addresses in `iommu_num_pages()`, and edge cases at exact boundary and page-size limits.
