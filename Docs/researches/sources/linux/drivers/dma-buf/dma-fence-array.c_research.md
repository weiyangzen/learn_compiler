# Research: sources/linux/drivers/dma-buf/dma-fence-array.c

## Purpose
Implements `dma_fence_array`, a container fence that represents either “all of these fences” or “any of these fences” and forwards signaling, errors, and deadline hints to/from its member fences.

## Important APIs/data structures
- `const struct dma_fence_ops dma_fence_array_ops`
- Allocation/initialization APIs:
  - `dma_fence_array_alloc()`
  - `dma_fence_array_init()`
  - `dma_fence_array_create()`
- Iteration/query helpers:
  - `dma_fence_match_context()`
  - `dma_fence_array_first()`
  - `dma_fence_array_next()`
- Internal callback machinery: `dma_fence_array_cb_func()`, `irq_dma_fence_array_work()`.

## Control flow
Initialization seeds the base fence, assigns a distinct lockdep class to avoid false recursive-lock warnings, stores the member fence array, sets `num_pending` to either one or the full fence count depending on `signal_on_any`, and marks the error field with a pending sentinel.

When software signaling is enabled, the array registers callbacks on every member fence and takes extra references on itself so it can survive until all callbacks complete. Each callback propagates the first member error and decrements `num_pending`; when the completion condition is met it queues IRQ work, which clears the pending-error sentinel, signals the array fence, and drops the extra reference.

Signaled-state checks either consult `num_pending` when signaling is already enabled or synchronously scan member fences otherwise. Release drops references to all member fences and frees the owned fence array.

## Dependencies
- Public fence core from `<linux/dma-fence-array.h>`.
- IRQ work, atomics, lockdep, and slab allocation.

## Integration points
- Used by higher-level code such as reservation-object aggregation and unwrap/merge helpers.
- Depends on callers to flatten nested fence containers before building arrays; the code explicitly warns against container recursion.

## Risks
- Nested container fences are explicitly unsupported and warned against due to recursion and stack-overflow concerns.
- Error propagation intentionally only records the first error before the container signals.
- Lifetime management is subtle because callbacks can outlive the initial signaling decision.

## Test/build signals
- Build signal: always linked into the DMA-BUF core.
- Test signal: covered by selftests in `st-dma-fence-unwrap.c` and reservation aggregation paths.
- Debug signal: lockdep-class reassignment indicates prior real-world locking validation needs.
