# Research: sources/linux/drivers/gpu/drm/i915/selftests/lib_sw_fence.c

## Purpose
This file provides small software-fence utilities for i915 selftests. It supplies no-op on-stack fences, timer-backed fences, and heap-allocated refcounted fences so tests can model asynchronous completion without full GPU request infrastructure.

## Important APIs/data structures
`__onstack_fence_init()` and `onstack_fence_fini()` initialize and finish stack-owned `i915_sw_fence` objects. `struct timed_fence` combines an `i915_sw_fence` with an on-stack timer. `struct heap_fence` wraps `i915_sw_fence` with a `kref` and RCU head. `heap_fence_create()` and `heap_fence_put()` manage heap lifetime.

## Control flow
On-stack fences start with one pending count and a no-op notify callback. Timed fences either arm a timer that commits the fence later or commit immediately if the expiry is already past. Heap fences start with two references; the fence free notification drops one, and explicit users drop the other, with final cleanup through `i915_sw_fence_fini()` and `kfree_rcu()`.

## Dependencies
The implementation depends on `lib_sw_fence.h`, `i915_sw_fence` primitives, kernel timers, `kref`, and RCU freeing.

## Integration points
Selftests use these helpers to gate progress, test wait paths, or emulate delayed completions.

## Risks
Incorrect finalization can leave timers active, commit fences twice, or leak heap fences. The heap fence notify path relies on the exact `FENCE_FREE` lifecycle callback.

## Test/build signals
Build signal comes from selftest compilation. Runtime signal is absence of timer warnings, leaked fence references, and failed waits in tests using these helpers.
