# Research: sources/linux/drivers/gpu/drm/xe/xe_sched_job.c

## Purpose
Implements Xe scheduler job allocation, fence arming, pushing, error propagation, dependency registration, and snapshot capture.

## Important APIs/Data Structures
- `xe_sched_job_module_init()`/`exit()` create/destroy slab caches.
- `xe_sched_job_create()` allocates jobs, preallocates LRC fences and chain fences, stores batch addresses, gets queue/runtime PM references, and initializes DRM scheduler state.
- `xe_sched_job_arm()` initializes LRC fences, builds fence chains for parallel queues, detects TLB flush needs, and arms DRM scheduler jobs.
- `xe_sched_job_push()` submits the job to the DRM scheduler entity.
- `xe_sched_job_set_error()`, `xe_sched_job_started()`, `xe_sched_job_completed()`, and snapshot helpers provide status and diagnostics.

## Control Flow
Job creation selects normal or parallel slab, initializes DRM scheduler job, preallocates per-width fences, stores batch addresses, increments queue job count, and gets runtime PM without resume. Arming must happen under appropriate VM locking for user queues, initializes per-LRC seqno fences, chains parallel fences, sets `job->fence`, and arms DRM scheduler state. Destruction releases fences, scheduler state, queue reference, and runtime PM.

## Dependencies
Depends on DRM GPU scheduler, DMA fence chains, Xe exec queues, LRC sequence fences, PM, VM locking, hardware fence IRQ, sync entries, and tracing.

## Integration Points
Used by exec submission, kernel queues such as PXP submit, migration jobs, and ring ops emission through `struct xe_sched_job` fields.

## Risks
Fence lifetime is delicate: preallocated fences are freed only if unused, and `job->fence` is a one-way relationship. Incorrect VM locking can race TLB flush state. Runtime PM references must balance through job destruction.

## Test/Build Signals
Build requires DRM scheduler and fence APIs. Runtime signals include successful job creation/arm/push/complete on single and parallel queues, injected error propagation, and snapshot output in fault paths.
