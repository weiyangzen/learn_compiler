# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_sched.h

## Purpose
`nouveau_sched.h` defines Nouveau's wrapper over the DRM GPU scheduler for VM_BIND/EXEC-style jobs.

## Important APIs/Data Structures
`enum nouveau_job_state` tracks lifecycle state. `struct nouveau_job_args` carries file, scheduler, credits, reservation usage, sync mode, in/out sync arrays, and operation callbacks. `struct nouveau_job` embeds `struct drm_sched_job` and stores client, scheduler, done fence, syncobj data, and `nouveau_job_ops`. `struct nouveau_sched` wraps `drm_gpu_scheduler`, one `drm_sched_entity`, an optional workqueue, mutex, and a tracked in-flight job list/waitqueue.

## Control Flow
The API initializes/finalizes jobs, submits jobs, marks them done, frees copied sync arrays, creates schedulers, and destroys schedulers. Operation callbacks define submit, armed-submit, run, free, and timeout behavior for concrete job types.

## Dependencies
It depends on DRM GPU scheduler, DRM GPUVM exec, syncobj types, DMA reservation usage, Nouveau client state, and Linux synchronization primitives.

## Integration Points
`nouveau_exec.c` supplies one concrete job type through this interface, and VM_BIND code is expected to share the same scheduler pattern. Channel/ABI code owns scheduler creation and destruction.

## Risks
The common scheduler owns syncobj copies and out-sync chain objects; concrete jobs must call common cleanup exactly once. Scheduler destruction waits for the tracked job list to empty, so missing `nouveau_job_done()` can hang teardown.

## Test/Build Signals
Build signals include DRM scheduler API compatibility. Runtime signals include ordered submissions, syncobj dependency waits, out-sync replacement/timeline points, timeout handling, and clean scheduler destroy after all jobs complete.
