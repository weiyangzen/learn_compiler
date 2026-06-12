# Research: sources/linux/include/linux/dmapool.h

## Purpose
This header declares DMA-coherent memory pool allocation APIs for small fixed-size blocks.

## Important APIs/data structures
- `struct dma_pool` is opaque to users.
- `dma_pool_create_node()`, `dma_pool_destroy()`, `dma_pool_alloc()`, and `dma_pool_free()` manage explicit pools.
- `dmam_pool_create()` and `dmam_pool_destroy()` provide device-managed pool lifetime.
- `dma_pool_create()` defaults allocation to `NUMA_NO_NODE`.
- `dma_pool_zalloc()` wraps `dma_pool_alloc()` with `__GFP_ZERO`.

## Control flow
Callers create a pool with size, alignment, boundary, and NUMA node requirements, allocate DMA-coherent elements, pass DMA handles to hardware, then return elements and destroy the pool. In `!CONFIG_HAS_DMA` builds, the inline stubs return `NULL` or no-op.

## Dependencies
The header depends on NUMA constants, scatterlist/GFP/DMA address types through included kernel headers, and `CONFIG_HAS_DMA` to select real declarations versus stubs.

## Integration points
DMA pools are used by drivers that need many small coherent descriptors or control blocks while respecting device alignment and boundary constraints. The managed API ties pool cleanup to `struct device` lifetime.

## Risks
Callers must not use the API in no-DMA builds without checking for `NULL`. Pool parameters must match hardware descriptor requirements; wrong alignment or boundary can produce device-visible corruption. Allocated blocks must be freed to the same pool with the matching DMA address.

## Test/build signals
Build success verifies the correct branch for `CONFIG_HAS_DMA`. Runtime signals include non-NULL pools/allocations, valid DMA handles, hardware descriptor operation, and clean teardown without DMA memory leaks.
