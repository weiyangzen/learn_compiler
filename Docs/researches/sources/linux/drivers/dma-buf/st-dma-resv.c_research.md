# Research: sources/linux/drivers/dma-buf/st-dma-resv.c

## Purpose
Implements selftests for reservation-object basics: initialization/locking, signaled-state tracking across usage classes, locked and unlocked iteration, and fence extraction.

## Important APIs/data structures
- Shared mock fence lock: `fence_lock`
- Mock fence constructor: `alloc_fence()`
- Subtests:
  - `sanitycheck`
  - `test_signaling`
  - `test_for_each`
  - `test_for_each_unlocked`
  - `test_get_fences`
- Top-level entry: `dma_resv()`

## Control flow
Each subtest creates a fresh `dma_resv`, reserves one fence slot, inserts a mock fence with a chosen `enum dma_resv_usage`, and then validates one aspect of the API. The unlocked-iteration test explicitly forces a cursor restart by corrupting `cursor.fences` after the first observation so the restart semantics are exercised. The top-level entry loops through all usage classes from `DMA_RESV_USAGE_KERNEL` to `DMA_RESV_USAGE_BOOKKEEP`, running the same subtests against each.

## Dependencies
- Reservation-object and fence APIs, spinlocks, slab allocation, and the shared selftest harness.

## Integration points
- Validates `dma-resv.c` behavior across all usage tiers.
- One of the top-level DMA-BUF selftests selected through `selftests.h`.

## Risks
- The unlocked-iteration test depends on restart semantics staying explicit and detectable.
- The tests focus on single-fence cases, so they validate API invariants more than large-set performance or compaction behavior.

## Test/build signals
- Build signal: only present with `CONFIG_DMABUF_SELFTESTS`.
- Runtime signal: failures print precise messages for locking, iteration, usage, or extraction mismatches.
- Functional signal: exercises each reservation usage class, not just one representative mode.
