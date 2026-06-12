# Research: sources/linux/drivers/gpu/drm/scheduler/sched_main.c

## Purpose

This file implements the DRM GPU scheduler core. It manages scheduler run queues, job selection, flow-control credits, hardware submission, completion cleanup, timeout/reset handling, job initialization and dependency APIs, scheduler lifecycle, workqueue pause/resume, and exported helper APIs used by DRM drivers.

## Important APIs/Data Structures

- Exported scheduler lifecycle/control APIs include `drm_sched_init`, `drm_sched_fini`, `drm_sched_stop`, `drm_sched_start`, `drm_sched_resubmit_jobs`, `drm_sched_fault`, `drm_sched_tdr_queue_imm`, `drm_sched_suspend_timeout`, `drm_sched_resume_timeout`, `drm_sched_wqueue_stop`, `drm_sched_wqueue_start`, `drm_sched_wqueue_ready`, and `drm_sched_is_stopped`.
- Exported job APIs include `drm_sched_job_init`, `drm_sched_job_arm`, `drm_sched_job_add_dependency`, `drm_sched_job_add_syncobj_dependency`, `drm_sched_job_add_resv_dependencies`, `drm_sched_job_add_implicit_dependencies`, `drm_sched_job_has_dependency`, `drm_sched_job_cleanup`, `drm_sched_increase_karma`, and `drm_sched_job_is_signaled`.
- Internal structures are those declared in `drm/gpu_scheduler.h`: `struct drm_gpu_scheduler`, `struct drm_sched_rq`, `struct drm_sched_entity`, `struct drm_sched_job`, `struct drm_sched_fence`, `struct drm_sched_backend_ops`, and `struct drm_sched_init_args`.
- `drm_sched_policy` is the module parameter controlling FIFO vs RR entity selection.

## Control Flow

Scheduler initialization copies init arguments, creates or adopts an ordered submit workqueue, allocates priority run queues, initializes pending-job lists and locks, and marks the scheduler ready. Entities push jobs into run queues, and `drm_sched_wakeup()` queues `work_run_job` when submission is not paused.

`drm_sched_run_job_work()` selects the highest-priority ready entity using FIFO or RR policy, checks flow-control credits, pops the next dependency-free job, adds its credits to the scheduler count, puts it on the pending list, calls the backend `run_job()` callback, signals the scheduled fence, installs a callback on the returned hardware fence, and schedules more work. Completion callbacks call `drm_sched_job_done()`, which subtracts credits, signals the finished fence, traces completion, and queues free-job work. `drm_sched_free_job_work()` removes finished jobs from the pending list and calls backend `free_job()`.

Timeout handling is driven by delayed `work_tdr`. The first pending job is passed to backend `timedout_job()`. Reset recovery uses `drm_sched_stop()` to pause work and stabilize pending jobs, and `drm_sched_start()` to reattach callbacks or complete jobs with errors. `drm_sched_resubmit_jobs()` remains as a deprecated legacy recovery helper.

Job setup flows through `drm_sched_job_init()` for allocation and dependency xarray setup, `drm_sched_job_arm()` for scheduler/fence initialization and scheduler choice, dependency-add helpers for syncobj/reservation/GEM fences, and `drm_sched_entity_push_job()` in `sched_entity.c` for submission.

## Dependencies

This file depends on Linux workqueues, wait queues, delayed work, DMA reservation objects, syncobjs, GEM objects, atomics, spinlocks, xarrays through job dependencies, and the scheduler backend callbacks supplied by DRM drivers. It includes `gpu_scheduler_trace.h` with `CREATE_TRACE_POINTS` and uses private helpers from `sched_internal.h`.

## Integration Points

DRM drivers instantiate `struct drm_gpu_scheduler`, provide `struct drm_sched_backend_ops`, create entities, initialize jobs, attach dependencies, and submit jobs. The scheduler integrates with DMA fences for ordering and completion, DRM syncobj and GEM reservation APIs for dependencies, Kbuild through `gpu-sched.o`, and tracing through the `gpu_scheduler` tracepoints.

## Risks

The core is highly concurrent. Credit accounting must remain balanced across run, completion, timeout, stop, and restart paths. Pending-list manipulation must not race with free-job work or timeout work. Backend callbacks must follow contracts: `run_job()` returns a referenced fence or error/NULL, `free_job()` releases job resources, `timedout_job()` chooses the right recovery status, and `cancel_job()` is needed to avoid leaks on teardown. Misuse of `drm_sched_job_cleanup()` after arming, missing job submission after arming, or zero-credit jobs are explicitly invalid. Deprecated resubmission has documented fence-model risks and should not be used in new code.

## Test/Build Signals

Build signals come from compiling `gpu-sched.o` with `CONFIG_DRM_SCHED`. Test signals include KUnit scheduler tests, driver command-submission tests, and stress cases for FIFO/RR policy, credit exhaustion, dependency deduplication, syncobj/reservation dependencies, timeout/reset recovery, scheduler teardown with pending jobs, and workqueue pause/resume. Runtime tracepoints should show coherent queue/run/done ordering and stable fence context/sequence data.
