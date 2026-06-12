# Research: sources/linux/drivers/dma-buf/st-dma-fence-unwrap.c

## Purpose
Implements selftests for fence-container flattening and merge behavior, covering arrays, chains, mixed chain/array containers, duplicate elimination, ordering, and context/seqno deduplication.

## Important APIs/data structures
- Mock constructors:
  - `__mock_fence()`
  - `mock_fence()`
  - `mock_array()`
  - `mock_chain()`
- Subtests:
  - `unwrap_array`
  - `unwrap_chain`
  - `unwrap_chain_array`
  - `unwrap_merge`
  - `unwrap_merge_duplicate`
  - `unwrap_merge_seqno`
  - `unwrap_merge_order`
  - `unwrap_merge_complex`
  - `unwrap_merge_complex_seqno`
- Top-level entry: `dma_fence_unwrap()`

## Control flow
Each test constructs specific combinations of plain fences, fence arrays, and fence chains, then iterates them with `dma_fence_unwrap_for_each()` or merges them with `dma_fence_unwrap_merge()`. The checks ensure all expected leaf fences are seen exactly once, duplicates are removed by context/recency, signaled fences are filtered out when merging, and ordering remains coherent even when equivalent inputs are arranged differently.

## Dependencies
- Fence core, array, chain, unwrap APIs, variadic argument handling, and the shared selftest harness.

## Integration points
- Directly validates the behavior of `dma-fence-unwrap.c`.
- One of the top-level entries executed by the DMA-BUF selftest harness.

## Risks
- The merge tests encode detailed expectations about sort/dedup semantics; even legitimate algorithmic refactors must preserve externally visible behavior or update the tests.
- Error cleanup in complex constructor paths is nontrivial and part of what these tests indirectly exercise.

## Test/build signals
- Build signal: linked only into `dmabuf_selftests`.
- Runtime signal: subtest logs identify the specific unwrap/merge scenario being exercised.
- Functional signal: covers duplicate elimination, mixed container flattening, and context-aware ordering.
