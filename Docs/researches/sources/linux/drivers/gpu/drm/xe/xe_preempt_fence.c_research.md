# Research: sources/linux/drivers/gpu/drm/xe/xe_preempt_fence.c

## Purpose
`xe_preempt_fence.c` implements Xe preempt fences, a `dma_fence` type used to suspend/preempt an exec queue and signal when the queue is safe for rebinding or further scheduling work.

## Important APIs/Data Structures
- `xe_preempt_fence_alloc()` allocates an unarmed fence object.
- `xe_preempt_fence_arm()` initializes the embedded `dma_fence` and associates it with an exec queue.
- `xe_preempt_fence_create()` combines allocation and arming.
- `xe_preempt_fence_free()` frees an unarmed fence.
- `xe_fence_is_xe_preempt()` identifies fences using the Xe preempt fence ops.
- `preempt_fence_ops` supplies driver/timeline names and `enable_signaling`.

## Control Flow
When signaling is enabled, the fence calls the queue's `suspend()` op, stores any immediate error, and queues work on the Xe preempt-fence workqueue. The worker enters the dma-fence signaling critical section, handles stored errors, checks reset status, waits for suspend completion, retries on `-EAGAIN`, marks errors if needed, signals the fence, queues VM rebind work, drops the exec-queue reference, and leaves the signaling section.

## Dependencies
This file depends on Linux dma-fence/workqueue/slab APIs, Xe exec queues, GuC exec queue state, GT debug logging, and VM rebind scheduling.

## Integration Points
- VM preempt-fence mode uses these fences to serialize rebinding with queue preemption.
- Exec queue ops provide `suspend()`, `suspend_wait()`, and `reset_status()`.
- The global ordered preempt-fence workqueue lives on `q->vm->xe`.

## Risks
- Workqueue ordering is important; blocking in the worker can stall all preempt fence signaling.
- The queue reference taken during arming is released only after worker completion, so every armed fence must signal or be otherwise cleaned up.
- Retry-on-`-EAGAIN` can loop if queue suspend never settles.
- Unarmed fences must be freed with `xe_preempt_fence_free()`, while armed fences use normal dma-fence lifetime.

## Test/Build Signals
- Compile coverage validates dma-fence ops and exec-queue API use.
- Runtime signals include VM rebind/preemption tests, queue reset paths, and lockdep around dma-fence signaling.
