# Research: sources/linux/drivers/gpu/drm/xe/xe_gpu_scheduler.h

## Purpose
`xe_gpu_scheduler.h` exposes the Xe scheduler wrapper API and convenience helpers around DRM GPU scheduler operations.

## Important APIs/data structures
It declares scheduler init/fini, submission start/stop, TDR resume, message add APIs, message lock/unlock helpers, scheduler stop/TDR queue/resubmit helpers, job invalidation, first-pending-job lookup, and `xe_sched_entity_init()`. It aliases entity finalization to `drm_sched_entity_fini`.

## Control flow
Inline helpers directly call DRM scheduler primitives. `xe_sched_resubmit_jobs()` iterates pending jobs and reruns jobs if replay restore is needed or the job is not signaled. `xe_sched_first_pending_job()` returns the first pending unsignaled Xe sched job.

## Dependencies
It includes Xe GPU scheduler types and Xe sched-job helpers, and relies on DRM scheduler iteration macros.

## Integration points
Submission backends use this header to initialize scheduler entities, stop/restart queues during reset/suspend, resubmit pending jobs, and inspect pending work.

## Risks
`xe_sched_resubmit_jobs()` directly calls the scheduler backend `run_job()` for pending jobs; backend implementations must tolerate this replay path. Entity init casts the Xe scheduler pointer array to DRM scheduler pointer type, so structure embedding assumptions must stay valid.

## Test/build signals
Build coverage validates DRM scheduler API compatibility. Runtime signals include TDR behavior, job invalidation, replay/resubmission, and message queue processing from the `.c` file.
