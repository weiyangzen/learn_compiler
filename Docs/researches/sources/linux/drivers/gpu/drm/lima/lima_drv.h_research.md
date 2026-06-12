# Research: sources/linux/drivers/gpu/drm/lima/lima_drv.h

## Purpose
This header defines Lima's DRM-file private state, submit aggregation structure, compatible-data shape, and module parameter exports shared across the driver.

## Important APIs/Data Structures
Externs expose `lima_sched_timeout_ms`, `lima_heap_init_nr_pages`, `lima_max_error_tasks`, and `lima_job_hang_limit`. `struct lima_drm_priv` stores per-file VM and context manager. `struct lima_submit` gathers pipe id, userspace BO descriptors, resolved BOs, task, context, fence flags, and syncobj handles. `struct lima_compatible` stores GPU id for DT matches. `to_lima_drm_priv` casts DRM file private data.

## Control Flow
The header has no runtime flow. Its structures carry state from ioctl parsing through GEM lookup, VM mapping, scheduler task initialization, and fence publication.

## Dependencies
It depends on DRM file types, Lima VM/BO/task forward declarations, and UAPI submit BO descriptors.

## Integration Points
`lima_drv.c` allocates `lima_drm_priv` on open and builds `lima_submit` in submit ioctl handling. `lima_gem.c` consumes `lima_submit` to lock BOs, add dependencies, queue work, and export output fences.

## Risks
The submit structure contains both userspace descriptors and kernel-resolved BO arrays, so allocation sizing and pointer layout must remain correct. Module parameters affect scheduling timeout, heap growth, and error retention globally.

## Test/Build Signals
Build checks the shared structure layout against `lima_drv.c` and `lima_gem.c`. Runtime signals include context creation, GEM submit with implicit/explicit sync, and heap BO allocation respecting the module parameter.
