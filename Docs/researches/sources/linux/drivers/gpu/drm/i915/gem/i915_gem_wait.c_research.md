# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_wait.c

## Purpose
This file implements waiting and priority boosting for GEM object fences, including the `DRM_IOCTL_I915_GEM_WAIT` ioctl and helper waits for migration fences. It bridges i915 request waits with generic DMA fence waits.

## Important APIs/Data Structures
Important APIs are `i915_gem_object_wait()`, `i915_gem_wait_ioctl()`, `i915_gem_object_wait_priority()`, `i915_gem_fence_wait_priority()`, `i915_gem_fence_wait_priority_display()`, and `i915_gem_object_wait_migration()`. The central data structures are `dma_resv`, `dma_resv_iter`, `dma_fence`, `dma_fence_array`, `dma_fence_chain`, `i915_request`, and `i915_sched_attr`.

## Control Flow
Waiting first scans reservation fences for i915 requests that have not started and boosts them through RPS/scheduler hooks. It then iterates read or write fences depending on `I915_WAIT_ALL`, waiting via `i915_request_wait_timeout()` for i915 fences or `dma_fence_wait_timeout()` for external fences. `i915_gem_object_wait()` maps timeout exhaustion to `-ETIME`.

The wait ioctl validates flags, looks up the object handle, records start time, waits interruptibly with priority and all-fence flags, updates the user timeout in nanoseconds, and returns `-EAGAIN` when scheduler/jiffy precision means a nonzero timeout remains after an `-ETIME`. Priority helpers recurse one level into fence arrays or the first fence in a chain.

## Dependencies
The file depends on Linux DMA fence arrays/chains, i915 engine scheduler hooks, RPS boost, GEM ioctl/object lookup, and moving-fence wait support from object code.

## Integration Points
Userspace wait ioctl calls this file. CPU access paths and physical pread/pwrite call `i915_gem_object_wait()`. Migration users call `i915_gem_object_wait_migration()` to synchronize accelerated moves.

## Risks
Timeout conversion between nanoseconds and jiffies intentionally rounds up and handles overflow; incorrect handling can break wait ABI tests. Reservation objects may contain external fences, so code must use generic DMA fence waits when not i915. Priority boosting order is pre-scanned to avoid inconsistent boosting decisions.

## Test/Build Signals
Runtime coverage includes wait ioctl timeout tests, busy-equivalent timeout zero behavior, signal interruption, external dma-buf fences, fence arrays/chains, display priority waits, and migration fence synchronization.
