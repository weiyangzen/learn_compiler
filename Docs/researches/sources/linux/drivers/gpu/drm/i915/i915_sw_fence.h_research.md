# Research: sources/linux/drivers/gpu/drm/i915/i915_sw_fence.h

## Purpose
`i915_sw_fence.h` declares the i915 software fence abstraction and public synchronization helpers for waiting on software fences, DMA fences, and DMA reservation objects.

## Important APIs/data structures
The central structure is `struct i915_sw_fence`, containing a waitqueue, notify callback, optional DAG-check flags, pending counter, and error field. The header defines `enum i915_sw_fence_notify`, `i915_sw_fence_notify_t`, `struct i915_sw_dma_fence_cb`, initialization macros, await functions, commit/complete helpers, and inline status helpers such as `i915_sw_fence_signaled()`, `i915_sw_fence_done()`, `i915_sw_fence_wait()`, and `i915_sw_fence_set_error_once()`.

## Control flow
Users initialize or reinitialize a fence with a notification function, add awaits while pending is positive, and call commit/complete to decrement pending. Completion status is encoded as `pending <= 0`, while fully done/free state is `pending < 0`.

## Dependencies
It includes Linux DMA fence, GFP, kref, notifier, and waitqueue headers and forward-declares completion and reservation types.

## Integration points
`i915_request`, DMA-fence work, HuC and timeline waits, and other internal asynchronous flows use this header to compose dependency chains.

## Risks
Awaiting after a fence has signaled is unsafe and returns false in the implementation. Callers must preserve waitqueue storage lifetime when passing explicit wait entries.

## Test/build signals
Build variants with lockdep and debug-object options validate initialization paths. Runtime signals are pending counter transitions and selftest coverage in the C implementation.
