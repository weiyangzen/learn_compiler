# Research: sources/linux/drivers/gpu/drm/lima/lima_drv.c

## Purpose
This file is the Lima DRM render driver entry point. It defines module parameters, DRM ioctls, file open/close behavior, DRM driver registration, error-state sysfs export, platform probe/remove, DT matching, and PM operations.

## Important APIs/Data Structures
Module parameters configure scheduler timeout, heap initial pages, retained error tasks, and job hang limit. IOCTL handlers cover get-param, GEM create/info/submit/wait, and context create/free. `lima_drm_driver` is a render/GEM/syncobj DRM driver with shmem GEM import support. `lima_block_reader` supports streaming binary error-state data from `lima_device.dump` and error task list.

## Control Flow
Open allocates per-file private state, creates a VM, and initializes context manager. Submit ioctl validates pipe/frame size/flags, copies BO descriptors and frame data from userspace, allocates a pipe-specific task, validates it through pipe callbacks, gets a context, builds `lima_submit`, and delegates to GEM submit. Probe initializes scheduler slabs, allocates `lima_device`, matches GPU id, allocates DRM device, initializes hardware/devfreq/runtime PM, registers DRM, and creates sysfs `error`. Remove unregisters sysfs/DRM, disables runtime PM, finalizes devfreq/device, releases DRM, and finalizes slabs.

## Dependencies
It depends on DRM core/ioctl/prime/syncobj UAPI, Linux platform/OF/PM runtime/uaccess/slab APIs, `lima_device`, `lima_gem`, `lima_ctx`, `lima_vm`, and scheduler slab helpers.

## Integration Points
Userspace Mesa/DRM clients enter through these ioctls. `lima_device.c` provides hardware setup and PM. `lima_gem.c` performs memory and scheduler submission. The sysfs error file exposes scheduler-captured dumps to debugging tools.

## Risks
Usercopy sizes and frame-size validation must match pipe task slabs. The code contains a stray-looking extra `};` after `lima_drm_driver` in this source snapshot, which would be a build risk if not hidden by surrounding context. Error-state read streams binary data under a mutex and depends on dump size/list consistency.

## Test/Build Signals
Build should compile the platform driver and ioctls. Runtime signals include DRM render node registration, successful parameter queries, context/GEM/submit/wait ioctls, sysfs error read/clear behavior, and runtime PM operation.
