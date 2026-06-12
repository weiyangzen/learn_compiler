# Research: sources/linux/drivers/gpu/drm/i915/selftests/lib_sw_fence.h

## Purpose
This header exposes reusable software-fence fixtures for i915 selftests. It hides debug-lock-class details for stack fences and declares timer and heap variants used by test code.

## Important APIs/data structures
`onstack_fence_init()` is a macro that either creates a static lock class key under `CONFIG_DEBUG_LOCK_ALLOC` or calls the implementation with no lock key otherwise. `struct timed_fence` contains an `i915_sw_fence` and `timer_list`. The public API includes `__onstack_fence_init()`, `onstack_fence_fini()`, `timed_fence_init()`, `timed_fence_fini()`, `heap_fence_create()`, and `heap_fence_put()`.

## Control flow
Tests initialize a stack fence with the macro, optionally wait on or chain it, then finalize it. Timed fences are initialized with an expiry and finalized after use. Heap fences are explicitly created and released by pointer.

## Dependencies
The header includes `i915_sw_fence.h` and kernel timer facilities, and assumes GFP flags for heap allocation.

## Integration points
It is consumed by i915 selftests needing lightweight synchronization primitives.

## Risks
Callers must pair initialization and finalization correctly. Stack fences are especially sensitive to escaping stack lifetime.

## Test/build signals
Compilation verifies the debug/non-debug macro paths. Runtime lockdep and timer diagnostics are useful signals for misuse.
