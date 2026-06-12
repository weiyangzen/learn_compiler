# Research: sources/linux/drivers/gpu/drm/xe/xe_sched_job.h

## Purpose
Declares Xe scheduler job APIs and inline reference/status helpers.

## Important APIs/Data Structures
- Lifecycle: `xe_sched_job_module_init()`, `xe_sched_job_module_exit()`, `xe_sched_job_create()`, `xe_sched_job_destroy()`.
- Submission: `xe_sched_job_arm()`, `xe_sched_job_push()`.
- Status/error: `xe_sched_job_set_error()`, `xe_sched_job_is_error()`, `xe_sched_job_started()`, `xe_sched_job_completed()`.
- Helpers: `to_xe_sched_job()`, seqno accessors, migration flush setter, snapshot APIs, and dependency addition.

## Control Flow
Inline reference helpers wrap `kref_get()`/`kref_put()` and call destroy at zero. Other flow is implemented in `xe_sched_job.c`.

## Dependencies
Includes scheduler job type definitions and forward-declares DRM printer, VM, and sync entry.

## Integration Points
Used by exec submission, ring ops, PXP submit, VM migration, scheduler backend, and diagnostics.

## Risks
Callers must arm before pushing and must preserve job references while accessing job fields. Migration flush flags must be set before ring emission.

## Test/Build Signals
Compiler coverage validates all callers against the scheduler job API; runtime coverage comes from command submission tests.
