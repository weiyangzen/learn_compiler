# Research: sources/linux/drivers/dma-buf/dma-fence-unwrap.c

## Purpose
Provides helper logic to iterate through fence containers (`dma_fence_array`, `dma_fence_chain`) as a flat stream of leaf fences, deduplicate them by context, and merge multiple containerized fence sets into one representative fence.

## Important APIs/data structures
- Iteration APIs:
  - `dma_fence_unwrap_first()`
  - `dma_fence_unwrap_next()`
- Array utilities:
  - `dma_fence_dedup_array()`
- Merge backend:
  - `__dma_fence_unwrap_merge()`
- Internal helpers:
  - `__dma_fence_unwrap_array()`
  - `fence_cmp()`

## Control flow
The unwrap cursor treats a chain head as the outer dimension and each chain node's contained array as the inner dimension. `dma_fence_unwrap_first()` grabs the head reference and returns the first leaf fence, while `dma_fence_unwrap_next()` advances inside the current array and then walks the chain when the array is exhausted.

Deduplication sorts fences first by context and then by recency within a context, dropping duplicate-context entries while retaining only the most recent fence.

Merge first scans all input fence/container roots to count unsignaled fences and track the latest timestamp from already signaled ones. It returns a private signaled stub if all work is already complete, directly returns a single remaining unsignaled fence as a fast path, or otherwise gathers and deduplicates unsignaled fences and wraps them in a new `dma_fence_array`.

## Dependencies
- Core fence, array, chain, and unwrap headers.
- Generic sort and slab allocation helpers.

## Integration points
- Used by sync-file import/export and higher-level aggregation code that needs container-insensitive fence handling.
- Closely coupled to `dma-fence-array.c` and `dma-fence-chain.c` semantics.

## Risks
- Ordering and deduplication rely on correct context/seqno semantics from fence producers.
- Merge allocates temporary arrays and can fail with `NULL` on memory pressure.
- Container flattening assumes the chain-contained element is array-compatible per the surrounding conventions.

## Test/build signals
- Build signal: always present in the DMA-BUF core.
- Test signal: targeted by `st-dma-fence-unwrap.c`, including duplicate elimination, merge ordering, and complex mixed-container scenarios.
