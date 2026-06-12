# Research: sources/linux/arch/sparc/include/asm/iommu-common.h

## Purpose
Defines shared SPARC IOMMU mapping-table bookkeeping used by the 64-bit IOMMU implementations and other DMA translation helpers.

## Important APIs/Data Structures
- `struct iommu_pool` models an allocatable mapping subrange with start/end/hint and a lock.
- `struct iommu_map_table` tracks DVMA base, shift, pool count, flush callback, flags, optional large pool, and bitmap map.
- Exports `iommu_tbl_pool_init`, `iommu_tbl_range_alloc`, and `iommu_tbl_range_free`.

## Control Flow
Platform IOMMU code initializes the map table, then allocates/frees ranges through the exported helpers. The split into multiple pools and optional large pool is meant to reduce lock contention and support special allocation constraints such as span-boundary avoidance.

## Dependencies
- Includes spinlock types, device structures, and page definitions.
- Used directly by `iommu_64.h`.

## Integration Points
DMA mapping layers and per-controller IOMMU code use this as the generic allocator substrate beneath hardware-specific page-table programming and flush operations.

## Risks
Allocator bugs here affect every consumer: overlapping DVMA windows, stale bitmap state, or missing flush callbacks would surface as device DMA corruption. Flags such as `IOMMU_NO_SPAN_BOUND` encode subtle hardware constraints.

## Test/Build Signals
Build signal is successful linkage of SPARC IOMMU code. Runtime signals are correct DMA mapping allocation/free behavior under device load and large-memory configurations.
