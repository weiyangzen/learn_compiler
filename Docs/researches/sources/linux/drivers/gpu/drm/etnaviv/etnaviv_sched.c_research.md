# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_sched.c

## Purpose
`etnaviv_sched.c` adapts Etnaviv submits to the DRM GPU scheduler. It runs jobs on hardware, detects and recovers hangs, allocates userspace-visible fence IDs, and releases submit references when scheduler jobs finish.

## Important APIs/Data Structures
Module parameters are `job_hang_limit` and `hw_job_limit`. Backend callbacks are `etnaviv_sched_run_job()`, `etnaviv_sched_timedout_job()`, and `etnaviv_sched_free_job()` in `etnaviv_sched_ops`. Public APIs are `etnaviv_sched_init()`, `etnaviv_sched_fini()`, and `etnaviv_sched_push_job()`.

## Control Flow
`etnaviv_sched_push_job()` serializes on `gpu->sched_lock`, allocates a cyclic user fence ID in `gpu->user_fences`, arms the scheduler job, stores the scheduler finished fence as `submit->out_fence`, takes a submit reference for the scheduler, and pushes the job. The run callback calls `etnaviv_gpu_submit()` unless the scheduler fence is already errored. Timeout handling first filters spurious timeouts and forward progress by checking completed fence, FE DMA address movement, and optional 3D primitive ID; on real hangs it stops the scheduler, increases karma, dumps state, resets the GPU, resubmits jobs, and restarts scheduling.

## Dependencies
It depends on DRM scheduler, DMA fences, Etnaviv dump, GEM submit layout, GPU MMIO helpers, and HI register definitions.

## Integration Points
Submit ioctl pushes jobs here; GPU hardware execution and recovery are delegated to `etnaviv_gpu_submit()` and `etnaviv_gpu_recover_hang()`. Fence IDs are consumed by wait ioctls through `gpu->user_fences`.

## Risks
Out-of-order fence ID/job arming would break userspace synchronization, hence the scheduler lock. Hangcheck uses hardware registers and must avoid racing perfmon register programming. Timeout constants affect false reset versus stalled job latency.

## Test/Build Signals
Build with DRM scheduler APIs. Runtime signals include fence ID allocation, job execution, no-hang timeout extension while FE progresses, core dump on true hang, scheduler resubmission, and submit ref release in `free_job`.
