# Research: sources/linux/drivers/gpu/drm/msm/msm_ringbuffer.c

## Purpose
This file creates and destroys MSM GPU ringbuffers and implements the DRM scheduler backend that runs submit jobs on a ring.

## Important APIs/Data Structures
Public APIs are `msm_ringbuffer_new()` and `msm_ringbuffer_destroy()`. The scheduler callbacks are `msm_job_run()` and `msm_job_free()` through `msm_sched_ops`. The `num_hw_submissions` module parameter controls scheduler credit limit.

## Control Flow
`msm_ringbuffer_new()` allocates ring state, creates a kernel GEM ringbuffer BO in the GPU VM, initializes ring pointers, stores memptrs, initializes a DRM GPU scheduler with MSM callbacks, initializes submit/preempt locks, and allocates a fence context. When the scheduler runs a job, `msm_job_run()` initializes the submit hardware fence, unpins active BOs under the LRU lock, locks the GPU, no-ops closed contexts, calls `msm_gpu_submit()`, restores command count, and returns a reference to the hardware fence.

## Dependencies
It depends on DRM GPU scheduler, MSM GEM kernel BO allocation, MSM fences, MSM GPU submit path, ringbuffer header definitions, and runtime GPU locking.

## Integration Points
Submitqueue entities target ring schedulers. `msm_gpu.c` later retires submits recorded on each ring and updates ring fences. Generation-specific GPU code writes PM4 packets into the ring memory using `OUT_RING()`.

## Risks
Scheduler jobs can complete before ioctl return, so submit references and ring in-flight lists must be balanced with retirement. The code assumes `MSM_GPU_RINGBUFFER_SZ` is a power of two. Closed contexts are turned into zero-command submits, preserving scheduling/fence flow without executing user commands.

## Test/Build Signals
Signals include scheduler initialization success, ring GEM allocation, fence context allocation, submit execution through `msm_job_run()`, correct behavior for closed contexts, and clean destruction after failed partial init.
