# Research: sources/linux/drivers/gpu/drm/msm/msm_fence.h

## Purpose
Declares msm fence context state, fence APIs, and wrap-safe fence sequence comparison helpers.

## Important APIs and Data Structures
`struct msm_fence_context` stores DRM device, timeline name, dma_fence context id, local index, last/completed fence counters, GPU-written fence pointer, spinlock, next deadline, deadline fence, hrtimer, and kthread work. Declared functions allocate/free contexts, test/update completion, allocate fences, and initialize fences. Inline helpers `fence_before()` and `fence_after()` implement signed 32-bit wrap comparisons.

## Control Flow
The header has no standalone runtime flow, but consumers use the comparison helpers to validate fence order and the context fields to coordinate IRQ completion, waits, and deadline boosting.

## Dependencies
Depends on `msm_drv.h`, DMA fence types through included headers, hrtimer, kthread work, spinlocks, and DRM device declarations.

## Integration Points
Included by fence implementation, submitqueue/wait code, GPU ringbuffer code, and any path that needs msm fence completion or ordering checks.

## Risks
The comparison helpers assume fence sequence numbers are 32-bit monotonically incrementing values and differences fit signed wrap semantics. Direct access to context fields should respect the documented spinlock and GPU writeback semantics. Deadline fields are shared with timer/work callbacks.

## Test and Build Signals
Build signal is successful inclusion in GPU and DRM wait paths. Runtime behavior is validated by fence wait tests, wraparound tests, and deadline boost behavior in `msm_fence.c`.
