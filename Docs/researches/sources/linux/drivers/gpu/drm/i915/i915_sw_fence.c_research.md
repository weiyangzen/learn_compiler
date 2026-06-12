# Research: sources/linux/drivers/gpu/drm/i915/i915_sw_fence.c

## Purpose
`i915_sw_fence.c` implements i915’s software fence primitive for N:M synchronization. It lets internal operations wait on other software fences, DMA fences, or reservation objects, propagate errors, and invoke completion/free notifications without recursive wakeup explosions.

## Important APIs/data structures
Exports include `__i915_sw_fence_init()`, `i915_sw_fence_reinit()`, `i915_sw_fence_commit()`, `i915_sw_fence_complete()`, `i915_sw_fence_await()`, `i915_sw_fence_await_sw_fence()`, `i915_sw_fence_await_sw_fence_gfp()`, `i915_sw_fence_await_dma_fence()`, `__i915_sw_fence_await_dma_fence()`, and `i915_sw_fence_await_reservation()`. Internal structures include DMA-fence callback wrappers and optional timer-backed wait callbacks.

## Control flow
Fences start with one pending reference. Await helpers increment pending and attach waitqueue or DMA-fence callbacks. Commit completes the initial reference; when pending reaches zero, the notify callback receives `FENCE_COMPLETE`, waiters are woken with error propagation, debug state is destroyed, and `FENCE_FREE` fires. Wake logic moves chained software fences to continuations to prevent unbounded recursive completion.

## Dependencies
It uses Linux waitqueues, atomics, DMA fences, DMA reservation iteration, timers, irq work, RCU freeing, debug objects, and `i915_selftest.h`.

## Integration points
Request submission and semaphore fences, HuC delayed loading, DMA-fence work, and object/reservation waits use this primitive.

## Risks
Cycles in the fence DAG can deadlock; optional DAG checking detects this. Callback allocation failures fall back to blocking waits only when GFP permits. Timer paths must avoid use-after-free between DMA completion and timeout work.

## Test/build signals
Selftests include `lib_sw_fence.c` and `i915_sw_fence.c`. Runtime signals include correct error propagation, absence of pending leaks, and debug-object validation.
