# Research: sources/linux/drivers/gpu/drm/imagination/pvr_queue.h

## Purpose

This header defines the public queue structures and APIs for the PowerVR DRM driver's job scheduling layer. It exposes the queue object layout needed by context/job code, fence context structures, queue lifecycle functions, job submission hooks, event processing, and device-level queue initialization/reset helpers.

## Important APIs/Data Structures

- `struct pvr_queue_fence_ctx` contains a DMA fence context ID, atomic sequence number, and spinlock for fences allocated by one queue timeline.
- `struct pvr_queue_cccb_fence_ctx` extends the base fence context with the single job waiting for CCCB space and a mutex protecting that job pointer.
- `struct pvr_queue_fence` embeds `struct dma_fence`, records the owning queue, and carries deferred release work.
- `struct pvr_queue` embeds the DRM scheduler and entity, job type, owning context, active/idle list node, in-flight job count, CCCB and job fence contexts, timeline UFO firmware object/value, last scheduled fence, CCCB, register-state object, firmware context offset, and geometry callstack address.
- Public functions cover UFO-backed fence detection, job init/arm/push/cleanup, queue create/kill/destroy, queue event processing, reset pre/post hooks, and device queue init/fini.

## Control Flow

- Device setup calls `pvr_queue_device_init()` to prepare queue lists, locking, and the scheduler workqueue.
- Context setup calls `pvr_queue_create()` for each queue required by the context type and receives a queue with scheduler/entity, CCCB, firmware register state, timeline UFO, and firmware context fields initialized.
- Job setup calls `pvr_queue_job_init()`, `pvr_queue_job_arm()`, dependency addition outside this header, and `pvr_queue_job_push()` to hand work to the DRM scheduler.
- Firmware progress or IRQ handling calls `pvr_queue_process()` while holding the device queue lock to signal completed fences and unblock CCCB waiters.
- Context teardown first calls `pvr_queue_kill()` to stop new entity submissions, then `pvr_queue_destroy()` when references allow resources to be released.
- Hard reset wraps all queues with `pvr_queue_device_pre_reset()` and `pvr_queue_device_post_reset()` so scheduler state is stopped and restarted coherently.

## Dependencies

- The header includes `<drm/gpu_scheduler.h>` for scheduler, entity, job, and fence types.
- It includes `<linux/workqueue.h>` for deferred fence release work.
- Internal dependencies include `pvr_cccb.h` for the client command buffer and `pvr_device.h` for device/context integration.
- It forward-declares `struct pvr_context` and `struct pvr_queue` while exposing full queue-related structures needed by other driver components.

## Integration Points

- `pvr_context` owns queue pointers and selects queues for job types through implementation-side helpers.
- `pvr_job` stores queue-managed fences and scheduler job state initialized and cleaned up by this API.
- Firmware command submission uses queue CCCB fields, timeline UFOs, context offsets, and register-state objects declared in `struct pvr_queue`.
- Power/reset code calls the device pre/post reset helpers and relies on queue active/idle tracking for watchdog and reset behavior.
- External/native synchronization can query `pvr_queue_fence_is_ufo_backed()` to determine whether a fence can be represented as a firmware-side UFO wait.

## Risks

- `struct pvr_queue` internals are exposed in the header, so changes to queue lifetime, locking, or firmware state layout can affect multiple driver subsystems.
- `cccb_fence_ctx.job` is documented as single-job due to DRM scheduler entity serialization; using the same context outside that serialization model would break the invariant.
- `last_queued_job_scheduled_fence` is used for combined geometry/fragment ordering and must be refcounted and cleared exactly once.
- Queue destruction must consider deferred fence release work and jobs that may still hold context references.
- Functions such as `pvr_queue_process()` have lock preconditions described in implementation, so callers must hold the correct device queue mutex even though the prototype cannot enforce it.

## Test/Build Signals

- Build signal: consumers should compile with direct access to `struct pvr_queue` fields used by context, job, power, and firmware setup code.
- Scheduler signal: queue-created jobs should move through init, arm, push, prepare, run, completion, cleanup, and free paths without leaking fences.
- Synchronization signal: UFO-backed fence detection should return true for this driver's scheduler and job fences and false for unrelated fences.
- Reset/teardown signal: queue kill, destroy, pre-reset, post-reset, and device fini should tolerate active, idle, blocked, and already-drained queues.
