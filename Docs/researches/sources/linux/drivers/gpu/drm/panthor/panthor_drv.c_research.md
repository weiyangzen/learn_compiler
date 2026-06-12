# Research: sources/linux/drivers/gpu/drm/panthor/panthor_drv.c

## Purpose
Implements the Panthor DRM driver front door: versioned uAPI copy helpers, ioctl handlers, sync object and job submission orchestration, file open/close, mmap dispatch, fdinfo/debugfs output, sysfs profiling, platform probe/remove, module init/exit, and DRM driver registration.

## Important APIs and Data Structures
Static submission structures include `panthor_sync_signal`, `panthor_job_ctx`, and `panthor_submit_ctx`, which coordinate syncobj/timeline fences, DRM scheduler jobs, and reservation locking. UAPI helper macros `PANTHOR_UOBJ_SET()` and `PANTHOR_UOBJ_GET_ARRAY()` implement size/stride-compatible object copying. Ioctl handlers cover device queries, VM create/destroy/bind/state, BO create/mmap/label/sync/query, group create/destroy/submit/state, tiler heap create/destroy, and user MMIO offset selection. The `drm_driver` advertises render, GEM, syncobj, timeline, and GPUVA support, with version 1.8.

## Control Flow
Device query either returns required object size or copies GPU/CSIF/timestamp/priority info. Group submit copies queue submits, creates scheduler jobs, collects all signal ops, locks VM reservation objects via `drm_exec`, adds wait dependencies in order, arms each job, updates in-batch signal fences, pushes jobs, and publishes fences to syncobjs after no-fail point. Async VM bind follows the same submit context pattern with VM bind jobs; sync VM bind executes operations immediately and updates `ops.count` on the failing index. BO creation validates flags, optionally binds an exclusive VM, and delegates to GEM. Mmap adjusts per-file user MMIO offsets before routing to device MMIO mapping or GEM mmap. Open allocates `panthor_file`, creates VM and group pools, and chooses 32-bit MMIO offsets for compat tasks; postclose destroys pools.

## Dependencies
Depends on DRM core, DRM exec, syncobj/timeline, scheduler, GEM, debugfs, PM runtime, platform bus, ARM timer when available, Panthor devfreq/device/FW/GEM/GPU/heap/MMU/scheduler APIs, and UAPI structs from `drm/panthor_drm.h`.

## Integration Points
`panthor_probe()` allocates `struct panthor_device` and calls `panthor_device_init()`. `panthor_remove()` calls unplug. Ioctls delegate most substantive work to VM, GEM, scheduler, heap, firmware, and device helpers. Fdinfo integrates devfreq, scheduler accounting, heap memory, and DRM memory stats. Sysfs `profiling` controls the device profiling mask consumed by fdinfo and scheduler sampling.

## Risks
Submission ordering is subtle: signal collection must happen before dependency resolution, and fences must only be pushed to external syncobjs after all failure points. Reservation locking protects scheduler entity fence sequence ordering. UAPI object size handling must preserve forward/backward compatibility and zero extension. User MMIO offset is mutable, so mmap uses `READ_ONCE()` and local offset adjustment. Privileged group priorities require CAP_SYS_NICE or DRM master. Errors after job ownership transfer must not double-put jobs.

## Test and Build Signals
Build requires all Panthor modules and selected DRM helper infrastructure. Runtime signals include successful probe for DT compatibles, passing ioctl validation, working VM bind and group submit with syncobj dependencies, correct fdinfo frequency/memory/accounting output, valid mmap for GEM and user MMIO offsets, and sysfs profiling accepting only declared flags.
