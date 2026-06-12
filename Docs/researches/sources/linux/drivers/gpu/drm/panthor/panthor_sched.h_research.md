# Research: sources/linux/drivers/gpu/drm/panthor/panthor_sched.h

## Purpose

`panthor_sched.h` declares the public interface for Panthor CSF scheduling. It exposes group lifecycle, job lifecycle, group pool lifecycle, scheduler device lifecycle, reset/PM hooks, event reporting, and fdinfo helpers.

## Important APIs/Data Structures

The header forward-declares scheduler-facing DRM and Panthor types, including `struct drm_sched_job`, `struct drm_exec`, `struct panthor_file`, `struct panthor_group_pool`, and `struct panthor_job`.

Main API groups:

- Group ioctls: `panthor_group_create()`, `panthor_group_destroy()`, `panthor_group_get_state()`.
- Job submission: `panthor_job_create()`, `panthor_job_get()`, `panthor_job_put()`, `panthor_job_vm()`, `panthor_job_update_resvs()`.
- Per-file group pools: `panthor_group_pool_create()`, `panthor_group_pool_destroy()`.
- Device scheduler lifecycle: `panthor_sched_init()`, `panthor_sched_unplug()`, `panthor_sched_pre_reset()`, `panthor_sched_post_reset()`, `panthor_sched_suspend()`, `panthor_sched_resume()`.
- Event hooks: `panthor_sched_report_mmu_fault()`, `panthor_sched_prepare_for_vm_destruction()`, `panthor_sched_report_fw_events()`.
- fdinfo: `panthor_fdinfo_gather_group_mem_info()` and `panthor_fdinfo_gather_group_samples()`.

## Control Flow

Driver initialization calls `panthor_sched_init()` after firmware interfaces are available. Per-file open creates a group pool; ioctls create groups and jobs. Job submission paths use `panthor_job_create()` and reservation update helpers before pushing work to DRM schedulers. Interrupt handling reports firmware events through `panthor_sched_report_fw_events()`. Reset and PM paths call scheduler pre/post/suspend/resume hooks. File close destroys group pools.

## Dependencies

The header relies on DRM scheduler and exec abstractions, Panthor file/device/VM types, and Panthor UAPI structures for group and queue create/submit/state operations.

## Integration Points

It is consumed by Panthor ioctl, MMU, firmware interrupt, reset, PM, and fdinfo code. `panthor_job_vm()` connects scheduler jobs back to VM reservation management, while `panthor_sched_report_mmu_fault()` connects MMU fault handling back to group termination logic.

## Risks

Callers must follow ownership rules: returned `drm_sched_job` pointers need matching put/free paths, group handles must come from the correct per-file pool, and reset/PM hooks must be ordered relative to MMU and firmware lifecycle. Event hooks are no-ops only when scheduler state is absent; most runtime callers expect an initialized scheduler.

## Test/Build Signals

Build signals include all scheduler, ioctl, and MMU translation units compiling against the header. Runtime signals include group pool create/destroy on file open/close, job submit and fence completion, scheduler reset path ordering, MMU fault reports causing group state updates, and fdinfo counters changing after completed profiled jobs.
