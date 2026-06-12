# Research: sources/linux/drivers/gpu/drm/panfrost/panfrost_drv.c

## Purpose
This file implements the Panfrost DRM platform driver and userspace ABI entry points. It handles DRM ioctls for parameters, BO creation/mapping/advice/labels/sync/info, job submission, job-context management, per-file open/close state, fdinfo/debugfs reporting, platform probe/remove, sysfs profiling, compatible data, and module registration.

## Important APIs/Data Structures
Key data includes the `panfrost_drm_driver_ioctls` table, `struct drm_driver panfrost_drm_driver`, per-file `struct panfrost_file_priv`, and `struct panfrost_compatible` platform data entries. Important APIs include DRM GEM handle/object lookup, syncobj lookup/replacement, DRM scheduler job initialization, `panfrost_gem_create()`, `panfrost_gem_mapping_get()`, `panfrost_job_push()`, `panfrost_mmu_ctx_create()`, `panfrost_jm_open()`, `drm_dev_register()`, and `devm_drm_dev_alloc()`.

## Control Flow
Platform probe allocates `struct panfrost_device`, reads compatible data and DMA coherency, initializes shrinker state, calls `panfrost_device_init()`, enables runtime PM, registers the DRM device, and registers the GEM shrinker. Open allocates per-file state, creates an MMU context, and opens the job manager with a default context. Submit validates arguments, resolves syncout and job context, allocates a job, initializes drm-sched state, imports sync dependencies, looks up BOs and mappings, pushes the job, and updates syncout with the render-done fence. Remove unregisters DRM, cleans the shrinker, disables runtime PM, and finalizes device resources.

## Dependencies
This file depends on DRM core, DRM ioctl/debugfs/syncobj/utils, Panfrost GEM/MMU/job/GPU/perfcnt/device subsystems, platform device and OF matching, runtime PM, module parameters, and optional ARM arch timer support.

## Integration Points
It is the top-level entry point from platform bus and from userspace render nodes. It exposes feature data read by Mesa/userspace, connects BO handles to MMU mappings and job scheduling, ties fdinfo to devfreq/profile counters, and declares compatible strings for ARM, Amlogic, Renesas, Allwinner, and MediaTek GPUs.

## Risks
Userspace ABI validation must remain strict because ioctls receive raw handles, pointers, sizes, and flags. Job submission spans syncobjs, GEM reservation locks, MMU mappings, and scheduler state, so error unwinding must keep references balanced. `unstable_ioctls` gates selected functionality through a module parameter. Compatible-data resource descriptions must match device trees, especially PM domains, regulator counts, and page-table quirks.

## Test/Build Signals
Build signals include a complete Panfrost module with DRM render, GEM, syncobj, debugfs, and PM support. Runtime signals include successful render-node registration, open/close without leaks, BO create/mmap/query/madvise/sync behavior, successful job submission with in/out syncobjs, fdinfo frequency/memory output, debugfs files when enabled, and clean probe/remove including shrinker cleanup.
