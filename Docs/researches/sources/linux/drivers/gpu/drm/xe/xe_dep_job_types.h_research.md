# Research: sources/linux/drivers/gpu/drm/xe/xe_dep_job_types.h

## Purpose
`xe_dep_job_types.h` defines the generic job object consumed by the Xe dependency scheduler. It lets subsystems submit work that runs after DRM scheduler dependencies are satisfied.

## Important APIs/Data Structures
- `struct xe_dep_job_ops` contains `run_job()` and `free_job()` callbacks.
- `struct xe_dep_job` embeds `struct drm_sched_job drm` and points to its operation table.

## Control Flow
Callers allocate a larger object embedding `struct xe_dep_job`, initialize the DRM scheduler job and ops, and submit it to a scheduler entity. When dependencies signal, the scheduler calls `run_job`; when the scheduler releases the job, it calls `free_job`.

## Dependencies
The file depends on `<drm/gpu_scheduler.h>` for `drm_sched_job` and fence scheduling semantics.

## Integration Points
`xe_dep_scheduler.c` unwraps `drm_sched_job` to `xe_dep_job` and dispatches these callbacks. Consumers can use this common type for deferred frees, invalidations, or similar dependency-bound tasks.

## Risks
The ops pointer must remain valid for the job lifetime. Callback implementations must obey DRM scheduler expectations, return fences correctly, and free only when the scheduler calls the free hook.

## Test/Build Signals
Compile-time type checks cover scheduler integration. Runtime tests should submit jobs with dependencies and verify run/free ordering and fence signaling.
