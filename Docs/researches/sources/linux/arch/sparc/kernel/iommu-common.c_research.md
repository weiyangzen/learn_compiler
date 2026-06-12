# Research: sources/linux/arch/sparc/kernel/iommu-common.c

## Purpose
Implements generic IOMMU mapping-table pool setup and range allocation/free logic shared by SPARC IOMMU users. It owns the bitmap allocator policy, pool hashing, flush-needed state, and boundary-aware range search.

## Important APIs/Data Structures
- Operates on `struct iommu_map_table` and `struct iommu_pool`.
- `iommu_tbl_pool_init()` partitions the map into pools and optionally a dedicated large-allocation pool.
- `iommu_tbl_range_alloc()` allocates bitmap ranges with alignment, boundary, and mask constraints.
- `iommu_tbl_range_free()` clears the bitmap range on release.

## Control Flow
- `setup_iommu_pool_hash()` seeds a per-CPU hash used to pick pools cheaply.
- Initialization sets table shift, optional lazy flush callback, span-boundary behavior, pool sizes, and spinlocks.
- Allocation chooses either the large pool or a hashed regular pool, searches from the current hint, falls back to rescans and other pools on failure, and triggers lazy flushes when wraparound or prior pressure requires them.
- Free maps a DMA address back to an entry when necessary and clears the bitmap under the owning pool lock.

## Dependencies
- Uses Linux bitmap and iommu-helper primitives, DMA segment-boundary helpers, and the architecture-visible `asm/iommu-common.h`.

## Integration Points
- Back-end allocator for SPARC DMA/IOMMU code such as `iommu.c`.
- The lazy flush hook allows hardware-specific TLB/TSB flush policy to remain outside the allocator core.

## Risks
- Allocation behavior depends on correct `table_map_base`, pool partitioning, and boundary math; bad configuration can cause subtle DMA aliasing or unnecessary fragmentation.
- The allocator uses retry/flush heuristics rather than global compaction, so sustained fragmentation can still fail allocations.

## Test/Build Signals
- Build signal is exported allocator support with no unresolved helpers.
- Runtime signals are successful DMA mapping under load and absence of `IOMMU_ERROR_CODE` allocation failures or boundary violations.
