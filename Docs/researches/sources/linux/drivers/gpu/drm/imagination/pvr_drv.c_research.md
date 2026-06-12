# Research: sources/linux/drivers/gpu/drm/imagination/pvr_drv.c

## Purpose
This file is the PowerVR DRM platform driver entry point and UAPI ioctl dispatcher. It implements buffer, VM, context, free-list, HWRT, job submission, device query, user-object copy helpers, DRM file lifetime, probe/remove, OF matching, runtime PM hooks, and module metadata.

## Important APIs/data structures
The file defines ioctl handlers for device query, BO creation/mmap offset, VM context create/destroy, VM map/unmap, context create/destroy, free-list create/destroy, HWRT dataset create/destroy, and job submission. It implements `pvr_get_uobj()`, `pvr_set_uobj()`, `pvr_get_uobj_array()`, and `pvr_set_uobj_array()`. `pvr_drm_driver_ioctls[]`, `pvr_drm_driver`, `pvr_probe()`, `pvr_remove()`, platform `of_device_id` data, and `pvr_driver` wire the driver into DRM and platform subsystems.

## Control flow
Probe allocates the DRM/PVR device, initializes power domains, reset semaphore, context and queue device state, runtime PM/autosuspend, watchdog, core device state, registers the DRM device, and initializes global xarrays. File open allocates `pvr_file` and per-file xarrays. Ioctls validate padding/flags, enter the DRM device where required, look up handles, delegate to subsystem helpers, and write handles/results back to userspace. Postclose destroys remaining contexts/free lists/HWRT/VM contexts. Remove verifies xarrays are empty, suspends runtime PM, finalizes the device, unplugs DRM, and tears down subsystems.

## Dependencies
It depends on DRM core/GEM/ioctl/file helpers, PowerVR context/free-list/GEM/HWRT/job/MMU/power/VM subsystems, UAPI headers, OF/platform/runtime PM, xarrays, module APIs, and copy_to/from_user helpers.

## Integration points
This is the main userspace-facing integration point. It binds UAPI commands to internal subsystems and registers the DRM render driver named `powervr`.

## Risks
UAPI validation must reject non-zero padding, reserved flags, invalid handles, overflowed ranges, and undersized user structs. File close ordering matters because contexts may reference VM mappings and queued work. Probe error paths must unwind initialized subsystems in reverse.

## Test/build signals
Signals include successful module probe/remove, DRM render node registration, ioctl validation tests, object lifetime tests on file close, VM map/unmap behavior, and no xarray leak WARNs during remove.
