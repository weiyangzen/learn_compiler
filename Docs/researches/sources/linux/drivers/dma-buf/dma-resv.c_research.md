# Research: sources/linux/drivers/dma-buf/dma-resv.c

## Purpose
Implements reservation objects (`struct dma_resv`), the implicit-synchronization container used to associate sets of fences with a shared resource. It manages storage, iteration, waiting, aggregation, replacement, and lockdep validation.

## Important APIs/data structures
- `struct dma_resv_list`: RCU-managed fence array with encoded usage bits.
- Lifecycle:
  - `dma_resv_init()`
  - `dma_resv_fini()`
- Mutation APIs:
  - `dma_resv_reserve_fences()`
  - `dma_resv_add_fence()`
  - `dma_resv_replace_fences()`
  - `dma_resv_copy_fences()`
- Iteration APIs:
  - `dma_resv_iter_first_unlocked()`
  - `dma_resv_iter_next_unlocked()`
  - `dma_resv_iter_first()`
  - `dma_resv_iter_next()`
- Query/aggregation APIs:
  - `dma_resv_get_fences()`
  - `dma_resv_get_singleton()`
  - `dma_resv_wait_timeout()`
  - `dma_resv_set_deadline()`
  - `dma_resv_test_signaled()`
  - `dma_resv_describe()`

## Control flow
The file stores active fences in an RCU-protected array where low pointer bits encode `enum dma_resv_usage`. Writers hold the ww-mutex and call `dma_resv_reserve_fences()` to ensure capacity, compacting signaled fences out as needed. `dma_resv_add_fence()` then either replaces an older/signaled fence in-place or appends a new entry, taking a reference on the inserted fence.

Readers can iterate while holding the lock or through unlocked RCU iteration. The unlocked iterator is restartable: if the underlying fence array changes during traversal or a fence cannot be ref-acquired safely, the cursor restarts from the new snapshot.

Higher-level helpers copy the fence set out, aggregate it into a singleton array fence, wait across the matching fence set, push deadline hints, or test whether all selected fences have already signaled.

The lockdep initcall constructs a synthetic locking scenario involving `dma_resv`, MM, reclaim, and notifier-style contexts so lockdep understands the intended wait-vs-signal ordering.

## Dependencies
- Public reservation and fence headers.
- RCU, ww-mutex, lockdep, MM/reclaim helpers, and seq_file.

## Integration points
- Primary implicit-sync storage used by `dma_buf.c`.
- Consumed by fence polling, sync-file export/import, CPU-access waits, and external driver resource tracking.
- Uses `dma_fence_array_create()` when a single representative fence is required.

## Risks
- Correctness relies on pointer-bit packing for usage values, so alignment assumptions matter.
- Unlocked iterators can restart; callers that accumulate state must explicitly handle `dma_resv_iter_is_restarted()`.
- Writers must reserve capacity before appending; debug configurations can intentionally validate incorrect slot reservation behavior.

## Test/build signals
- Build signal: always part of the DMA-BUF core.
- Test signal: directly covered by `st-dma-resv.c`.
- Debug signal: lockdep initcall intentionally primes complex lock relationships around wait and reclaim paths.
