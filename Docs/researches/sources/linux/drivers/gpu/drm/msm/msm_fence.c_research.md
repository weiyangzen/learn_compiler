# Research: sources/linux/drivers/gpu/drm/msm/msm_fence.c

## Purpose
Implements msm GPU fence contexts and dma_fence operations backed by GPU-written fence sequence numbers, including deadline-based devfreq boost support.

## Important APIs and Data Structures
Public APIs are `msm_fence_context_alloc()`, `msm_fence_context_free()`, `msm_fence_completed()`, `msm_update_fence()`, `msm_fence_alloc()`, and `msm_fence_init()`. Local `struct msm_fence` embeds `struct dma_fence` and points to `struct msm_fence_context`. The context stores the GPU-written `fenceptr`, sequence counters, spinlock, deadline hrtimer, and kthread work.

## Control Flow
Context allocation initializes sequence numbers near 32-bit rollover, writes the initial fence pointer, allocates a dma_fence context, initializes deadline timer/work, and names the timeline. `msm_fence_init()` attaches a preallocated fence to a context and initializes dma_fence with incremented seqno. Completion checks compare both cached `completed_fence` and the GPU-written pointer. IRQ/recovery code calls `msm_update_fence()` to advance cached completion and cancel deadline timer if reached. `set_deadline` records the earliest pending deadline and schedules boost work 3 ms before it or immediately if already late.

## Dependencies
Depends on Linux dma_fence, hrtimers, kthread work, msm GPU worker/devfreq boost, and fence comparison helpers declared in `msm_fence.h`.

## Integration Points
GPU ringbuffer/submit code allocates one fence context per timeline and initializes fences for submissions. `msm_drv.c` fence wait paths use dma_fence deadline boosting. GPU IRQ/recovery updates completed fence state through `msm_update_fence()`.

## Risks
`fenceptr` is volatile and may point into write-combined memory, so completion checks prefer cached state first. Deadline tracking only stores one next deadline and notes it does not fully model multiple queued deadlines. `msm_fence_context_free()` does not explicitly cancel deadline timer/work, so owners must ensure quiescence. Sequence comparisons rely on signed 32-bit wrap behavior and are deliberately initialized near rollover to catch bugs.

## Test and Build Signals
Runtime validation should cover fence allocation/init, completion before and after GPU pointer update, 32-bit rollover comparisons, wait timeout behavior, deadline boost scheduling/canceling, and recovery-path `msm_update_fence()` calls.
