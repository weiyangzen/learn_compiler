# Research: sources/linux/include/uapi/drm/rocket_accel.h

## Purpose
This header defines a compact DRM accelerator UAPI for Rocket NPU devices. It provides buffer creation and mapping information, explicit CPU/NPU ownership transitions, and job submission built from tasks and BO dependency lists.

## Important APIs/Data Structures
The ioctl set is `DRM_IOCTL_ROCKET_CREATE_BO`, `SUBMIT`, `PREP_BO`, and `FINI_BO`. `drm_rocket_create_bo` returns a GEM handle, private NPU DMA address, and mmap offset. `drm_rocket_prep_bo` starts CPU ownership, waits for outstanding NPU jobs up to `timeout_ns`, and performs cache synchronization. `drm_rocket_fini_bo` ends CPU ownership and synchronizes for NPU access. Work submission uses `drm_rocket_task`, `drm_rocket_job`, and `drm_rocket_submit`, with struct-size fields for forward-compatible arrays.

## Control Flow
Userspace creates BOs, maps them if needed using the returned fake offset, prepares BOs before CPU access, finalizes them before NPU use, builds tasks that point at register command buffers, groups tasks into jobs, and submits an array of jobs. Each job identifies input and output BO handle arrays so the kernel can schedule jobs with dependencies and run all tasks in a job sequentially on one core.

## Dependencies
The header includes `drm.h`, uses DRM ioctl encoding and GEM handles, and relies on Linux UAPI integer types. It assumes an NPU address space where returned DMA addresses are private to a DRM file descriptor and valid for the GEM handle lifetime.

## Integration Points
The ABI integrates with DRM GEM for BO lifetime, `mmap()` via fake offsets, kernel job scheduling, cache-management paths for CPU/NPU ownership, and userspace NPU runtime code that prepares register command buffers and BO dependency lists.

## Risks
The kernel must validate user pointer arrays, `task_struct_size`, `job_struct_size`, counts, and reserved fields. DMA addresses are private to the DRM fd, so sharing or caching them across handles/fds is unsafe. Cache coherency depends on correct `PREP_BO`/`FINI_BO` ordering. Dependency tracking can break if input/output BO lists are incomplete or incorrect.

## Test/Build Signals
Signals include UAPI header compilation, ioctl-number stability, and tests for BO create/mmap, prep timeout behavior, fini cache synchronization, reserved-field rejection, job/task struct-size handling, invalid counts, and dependency ordering across input/output BOs.
