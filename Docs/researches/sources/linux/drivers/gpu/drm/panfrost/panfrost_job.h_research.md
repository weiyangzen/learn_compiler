# Research: sources/linux/drivers/gpu/drm/panfrost/panfrost_job.h

## Purpose
This header defines Panfrost job and job-manager context structures and declares the job-manager API. It is the shared contract between ioctl submission, scheduler implementation, device lifecycle, fdinfo/debugfs, and reset paths.

## Important APIs/Data Structures
`struct panfrost_job` embeds `drm_sched_job` and stores refcount, device/MMU/context pointers, hardware completion and render-done fences, job-chain pointer, requirements, flush ID, BO/mapping arrays, engine usage pointer, and profiling timestamps/cycles. `NUM_JOB_SLOTS` is three. `struct panfrost_jm_ctx` stores scheduler entities per slot plus refcount and destroyed state. The header declares context create/destroy/get/put/from-handle, job-manager init/fini/open/close, IRQ reset/enable/suspend, idle check, slot selection, job push, and job put.

## Control Flow
The header itself has no executable flow. It defines job lifetime: ioctl code allocates/fills `struct panfrost_job`, job manager submits it through DRM scheduler, IRQ/reset paths complete or cancel it, and refcounted cleanup releases fences, BOs, mappings, and contexts. Per-file open creates a default job context; close destroys all contexts.

## Dependencies
It depends on Panfrost uAPI definitions and DRM GPU scheduler types. It forward-declares Panfrost device/GEM/file-private structures.

## Integration Points
Included by `panfrost_device.h`, `panfrost_drv.c`, `panfrost_job.c`, `panfrost_dump.c`, and code needing engine names or context APIs. The structures bridge userspace job-submission ABI to DRM scheduler and hardware job slots.

## Risks
Any structure layout or field lifetime change affects scheduler, ioctl, dump, reset, and cleanup code. `engine_usage` can be nulled when jobs outlive their file context, so users must check before updating. The fixed slot count and engine-name array must remain consistent.

## Test/Build Signals
Signals include compile-time agreement between `NUM_JOB_SLOTS` and engine names, successful context lifecycle tests, job cleanup without leaks, and fault/reset tests that safely handle jobs whose contexts were destroyed.
