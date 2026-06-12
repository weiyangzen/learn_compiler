# Research: sources/linux/kernel/dma/pool.c

## Purpose
`pool.c` implements atomic coherent DMA allocation pools. These pools provide preallocated, DMA-suitable, zeroed memory for contexts where normal coherent allocation may sleep or require memory encryption changes.

## Important APIs/Data Structures
- `atomic_pool_dma`, `atomic_pool_dma32`, and `atomic_pool_kernel` are `gen_pool` instances for different DMA zones.
- `atomic_pool_size` is configured by the `coherent_pool=` early parameter or derived from RAM size.
- `atomic_pool_work` expands pools asynchronously when free space drops below the target size.
- `dma_alloc_from_pool()` allocates memory from a suitable pool and returns the backing `struct page`.
- `dma_free_from_pool()` frees an address back to the matching pool.
- `dma_atomic_pool_debugfs_init()` exposes pool size counters under debugfs.

## Control Flow
Boot parsing may set `atomic_pool_size`. During `postcore_initcall`, the file sizes the default pool, initializes the resize work item, creates zone-specific pools if the corresponding memory zones exist, and adds debugfs counters. Pool expansion allocates from CMA when the default CMA area fits the target zone, otherwise from the page allocator, prepares the memory for coherent DMA, optionally remaps it, decrypts it, and adds it to the `gen_pool`. Runtime allocation tries pools in an order based on GFP zone flags, verifies the optional physical-address predicate, zeroes the allocation, and schedules background expansion if the pool is running low.

## Dependencies
- Generic allocator support from `linux/genalloc.h`.
- CMA, page allocator, zone, and GFP infrastructure.
- DMA direct/remap helpers, especially `dma_common_contiguous_remap()` when `CONFIG_DMA_DIRECT_REMAP` is enabled.
- Memory encryption helpers `set_memory_decrypted()` and `set_memory_encrypted()`.
- Debugfs and workqueue infrastructure.

## Integration Points
- Used by DMA allocation paths needing atomic coherent memory.
- Dynamic SWIOTLB allocation can use these pools for atomic allocations on encrypted-memory systems.
- Exposes pool size telemetry through debugfs under `dma_pools`.
- Relies on architecture DMA preparation through `arch_dma_prep_coherent()`.

## Risks
- Encryption/decryption transitions are failure-sensitive; if re-encryption fails after a partial setup, memory may intentionally leak to avoid unsafe reuse.
- Pool exhaustion causes warnings and can fail atomic DMA allocations.
- Zone selection must respect device DMA addressing limits; falling back to an unsuitable pool can be rejected by `phys_addr_ok`.
- Background expansion is best-effort, so bursty atomic allocation workloads can still exhaust pools.

## Test/Build Signals
- Build depends on coherent DMA pool configuration and optional `CONFIG_ZONE_DMA`, `CONFIG_ZONE_DMA32`, and `CONFIG_DMA_DIRECT_REMAP`.
- Boot logs report preallocated pool sizes or allocation failures.
- Debugfs counters show zone pool growth.
- Runtime tests should exercise GFP_KERNEL, GFP_DMA, and GFP_DMA32 allocation order, pool exhaustion, free/reuse, and encrypted-memory paths where available.
