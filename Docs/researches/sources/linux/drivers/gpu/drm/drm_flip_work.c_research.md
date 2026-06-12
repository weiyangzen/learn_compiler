# Research: sources/linux/drivers/gpu/drm/drm_flip_work.c

## Purpose
This file implements a small helper for deferring page-flip-related callbacks from interrupt or atomic contexts into a workqueue. Producers queue opaque values, a commit step moves them to a committed list, and a worker invokes the registered callback for each committed task.

## Important APIs/Data Structures
- `struct drm_flip_task` stores a list node and opaque `data`.
- `drm_flip_work_init()` initializes `struct drm_flip_work`, its queued and committed lists, spinlock, callback, name, and worker.
- `drm_flip_work_queue()` allocates a task and appends it to the queued list, using `GFP_KERNEL` or `GFP_ATOMIC` depending on sleepability.
- `drm_flip_work_commit()` moves queued tasks to the committed list and queues work on the supplied workqueue.
- `drm_flip_work_cleanup()` warns if tasks remain queued or committed.

## Control Flow
Queueing allocates a `drm_flip_task`, stores the caller-provided value, and appends it to `work->queued` under `work->lock`. If allocation fails, the callback is invoked immediately as a fallback. Commit splices all queued tasks into `work->commited`, reinitializes the queued list, and schedules `flip_worker`.

The worker repeatedly splices the committed list into a local list under the spinlock, exits if empty, and otherwise calls `work->func(work, task->data)` for each task before freeing it. The loop handles tasks committed while the worker is already running.

## Dependencies
The helper depends on Linux workqueues, spinlocks, lists, slab allocation, and DRM utility helpers such as `drm_can_sleep()`. It exposes symbols for DRM drivers that need to bridge vblank/page-flip timing with process-context cleanup or callbacks.

## Integration Points
Display drivers can queue work before or during vblank handling and call `drm_flip_work_commit()` from the flip-completion point to run cleanup or notification callbacks on a chosen workqueue. The callback signature is `drm_flip_func_t` and receives both the flip-work object and the opaque queued value.

## Risks
If allocation fails, callback execution happens synchronously in the queueing context, which may be interrupt or atomic context; callback implementations must tolerate this fallback or avoid requiring sleeping behavior. `drm_flip_work_cleanup()` only warns about leaked tasks and does not drain them. The field name `commited` is intentionally used by the structure but easy to misspell in readers. Callers are responsible for choosing a live workqueue and ensuring cleanup after worker completion.

## Test/Build Signals
Build coverage comes from DRM drivers using `drm_flip_work`. Functional signals include ordered delivery of queued values after commit, correct behavior when multiple commits occur while the worker runs, warning-free cleanup after draining, and safe operation when queueing from non-sleepable contexts.
