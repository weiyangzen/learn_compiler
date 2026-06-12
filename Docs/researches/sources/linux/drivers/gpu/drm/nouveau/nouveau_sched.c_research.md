# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_sched.c

## Purpose
`nouveau_sched.c` implements the common job and scheduler lifecycle used by Nouveau asynchronous GPU jobs.

## Important APIs/Data Structures
The implementation exports `nouveau_job_init()`, `nouveau_job_fini()`, `nouveau_job_submit()`, `nouveau_job_done()`, `nouveau_job_free()`, `nouveau_sched_create()`, and `nouveau_sched_destroy()`. It defines one scheduler priority/runqueue and DRM scheduler backend ops for run, timeout, and free.

## Control Flow
Job init copies in/out sync arrays, allocates syncobj and fence-chain storage for out syncs, and initializes `drm_sched_job`. Submission resolves in-sync fences as scheduler dependencies, pre-resolves out-sync objects/chains, serializes through the scheduler mutex, calls the concrete submit callback, tracks the job in the scheduler list, arms the DRM scheduler job, stores the done fence, calls armed-submit, attaches out-sync fences, pushes the job, and optionally waits for synchronous jobs. Run delegates to the concrete `.run`; timeout stops the scheduler, calls the concrete timeout if present, then restarts; free finalizes the job.

## Dependencies
Dependencies include DRM GPU scheduler, DRM syncobj/timeline syncobj, DMA fence chains, GPUVM exec, Nouveau logging/client helpers, and concrete job operations from EXEC or VM_BIND paths.

## Integration Points
This file is the common scheduler path for `nouveau_exec.c` and other Nouveau GPUVM jobs. It connects Nouveau UAPI sync arrays to DRM scheduler dependencies and syncobj signaling.

## Risks
The code must not fail after a concrete submit succeeds, because armed-submit is guaranteed. Out-sync preparation must be cleaned on every pre-arm error. Destroy waits for the in-flight job list, so a concrete `.free` path must call `nouveau_job_done()` via its job-specific free logic.

## Test/Build Signals
Runtime signals include syncobj wait/signal behavior, timeline syncobj point insertion, job timeout channel handling, no scheduler teardown hangs, and correct state transitions in debug/instrumented builds.
