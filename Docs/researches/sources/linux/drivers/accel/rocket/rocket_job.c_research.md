# Research: sources/linux/drivers/accel/rocket/rocket_job.c

## Purpose
Implements Rocket job submission and execution: userspace job parsing, DRM scheduler integration, BO dependency fencing, hardware register submission, IRQ completion, timeout-triggered reset, and scheduler entity lifecycle.

## Important APIs/Data Structures
`struct rocket_task` captures one userspace regcmd pointer/count pair. `struct rocket_job` wraps a `drm_sched_job` plus input/output BO arrays, task list, completion fences, per-file IOMMU domain reference, and refcount. Public entry points are `rocket_ioctl_submit()`, `rocket_job_init()`, `rocket_job_fini()`, `rocket_job_open()`, `rocket_job_close()`, and `rocket_job_is_idle()`.

## Control Flow
`rocket_ioctl_submit()` copies an array of jobs from userspace and feeds each to `rocket_ioctl_submit_job()`. That path creates a scheduler job, copies task descriptors, looks up BO handles, grabs the file’s IOMMU domain, and pushes the job onto the scheduler after reserving and attaching BO fences. `rocket_job_run()` is the scheduler backend entry point: it creates a completion fence, powers the core, attaches the job domain to the core’s IOMMU group, records the in-flight job, and programs hardware registers through `rocket_job_hw_submit()`. IRQs advance multi-task jobs or signal completion; timeout/reset paths stop the scheduler, detach the IOMMU group, reset hardware, and restart scheduling.

## Dependencies
Depends on DRM scheduler/fence/GEM helpers, runtime PM, IOMMU attach/detach, threaded IRQs, and Rocket core/device/private state headers.

## Integration Points
This file is the execution backend for the `ROCKET_SUBMIT` ioctl wired in `rocket_drv.c`. It consumes BOs created in `rocket_gem.c`, uses the per-file domain and sched entity from `rocket_drv.h`, and drives MMIO state declared in `rocket_core.h`.

## Risks
There are several delicate lifetime boundaries: scheduler-owned job refs, explicit `done_fence` refs, per-file domain refs, and BO reservation locks. The code also mixes runtime PM and IOMMU attach/detach inside timeout and IRQ paths, so any imbalance can strand the device powered or leave stale mappings attached. Multi-task jobs rely on `next_task_idx` and the IRQ path to resubmit the next task without losing the job context.

## Test/Build Signals
Runtime signals include successful `ROCKET_SUBMIT` calls, attached implicit fences on output BOs, IRQ-driven fence completion, and timeout logs followed by scheduler reset recovery. `JOB_TIMEOUT_MS` fixes the reset threshold at 500 ms.
