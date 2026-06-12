# Research: sources/linux/drivers/gpu/drm/xe/xe_dep_scheduler.c

## Purpose
`xe_dep_scheduler.c` implements a small generic dependency scheduler on top of the DRM GPU scheduler. It runs Xe dependency jobs only after their input fences have signaled, without tying them to a hardware engine.

## Important APIs/Data Structures
- `struct xe_dep_scheduler` embeds `struct drm_gpu_scheduler`, a single `drm_sched_entity`, and an RCU head for delayed freeing.
- `sched_ops.run_job` unwraps `struct xe_dep_job` and calls `dep_job->ops->run_job()`.
- `sched_ops.free_job` calls `dep_job->ops->free_job()`.
- `xe_dep_scheduler_create()` allocates, initializes the scheduler and entity, and sets scheduler credit limit from `job_limit`.
- `xe_dep_scheduler_fini()` finalizes entity/scheduler and frees via `kfree_rcu()`.

## Control Flow
Creation allocates the scheduler, initializes a DRM scheduler with one run queue and no timeout, then initializes one scheduler entity bound to it. Submitted dependency jobs flow through DRM scheduler dependency handling, then `run_job`, and later `free_job`. Finalization shuts down the entity and scheduler before RCU-delayed object free.

## Dependencies
The implementation depends on DRM GPU scheduler APIs, Linux slab allocation, `xe_dep_job_types.h`, and `xe_device_types.h` for device access. Scheduler fences may expose scheduler internals long enough to require RCU freeing.

## Integration Points
Consumers obtain `xe_dep_scheduler_entity()` and submit jobs embedding `struct xe_dep_job`. Intended users include deferred resource frees and invalidation work that should wait for existing fences.

## Risks
The implementation assumes job ops are valid and complete. A bad `run_job` fence return or missing `free_job` cleanup can stall or leak scheduler jobs. Finalization must be ordered after submissions stop.

## Test/Build Signals
Build signals are type-level DRM scheduler compatibility. Runtime tests should verify dependency ordering, job-limit behavior, callback invocation, and safe fini after exported scheduler fences exist.
