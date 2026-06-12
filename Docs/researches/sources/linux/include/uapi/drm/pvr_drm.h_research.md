# Research: sources/linux/include/uapi/drm/pvr_drm.h

## Purpose
This header defines the public DRM UAPI for Imagination PowerVR GPUs. It is a userspace/kernel ABI contract for device discovery, GEM buffer allocation, GPU virtual memory management, render/compute/transfer context creation, free-list and HWRT dataset management, and job submission. The file is explicit that structures are append-only, padded, type-aligned, and must have reserved fields zeroed, making it a strict ABI surface rather than driver-internal logic.

## Important APIs/Data Structures
The ioctl set is built with `PVR_IOCTL()` and includes `DRM_IOCTL_PVR_DEV_QUERY`, `CREATE_BO`, `GET_BO_MMAP_OFFSET`, `CREATE_VM_CONTEXT`, `VM_MAP`, `VM_UNMAP`, `CREATE_CONTEXT`, `CREATE_FREE_LIST`, `CREATE_HWRT_DATASET`, and `SUBMIT_JOBS`. `struct drm_pvr_obj_array` is the central versioned array wrapper, carrying `stride`, `count`, and a user pointer so indirect arrays can evolve like top-level ioctl structs. Device query structures include `drm_pvr_dev_query_gpu_info`, `runtime_info`, `quirks`, `enhancements`, `heap_info`, and `static_data_areas`. Resource structures include BO creation flags, VM map/unmap arguments, context type/priority enums, free-list creation arguments, HWRT geometry/render-target descriptors, `drm_pvr_sync_op`, `drm_pvr_job`, and `drm_pvr_ioctl_submit_jobs_args`.

## Control Flow
Userspace normally queries the device first, using `drm_pvr_ioctl_dev_query_args` to size and fetch GPU identity, runtime limits, heaps, static data areas, quirks, and enhancements. It then creates BOs, obtains mmap offsets only when CPU mapping is allowed, creates a VM context, maps BO ranges into heap-backed GPU virtual address space, and creates GPU contexts bound to that VM. Render setup may allocate free lists and HWRT datasets before job submission. `SUBMIT_JOBS` sends an array of `drm_pvr_job` records with command stream pointers, type-specific flags, optional HWRT references, and sync operations; if submission fails, `jobs.count` reports the failing array index.

## Dependencies
The header includes `drm.h`, `linux/const.h`, and `linux/types.h`. It depends on DRM command numbering, `DRM_IO*` ioctl encoding, GEM handles, DRM syncobj/timeline-syncobj semantics, and Linux fixed-width UAPI integer types. It intentionally uses `__u64` for user pointers and GPU addresses to maintain 32-bit/64-bit compatibility.

## Integration Points
This ABI integrates with Mesa/PowerVR userspace drivers, generic DRM GEM handle lifetime, `mmap()` through fake DRM offsets, DRM syncobj synchronization, and GPU firmware/parameter-manager memory requirements. Heap and static data queries are integration contracts between the kernel driver and userspace memory manager. Context priority also integrates with kernel permission checks for elevated priorities.

## Risks
The main risks are ABI breakage from reordering enums, changing struct layout, failing to zero padding, or misusing `stride`/`count` in indirect arrays. BO flags have invalid combinations, notably PM/firmware protection versus CPU userspace access. VM map requests must fit exactly inside advertised heaps and obey host and device page alignment. Job flags are type-specific, so accepting reserved bits or mixing context/job types can create validation or security bugs.

## Test/Build Signals
This file should compile as a UAPI C/C++ header and survive userspace ABI checks around struct size, alignment, and ioctl numbers. Useful signals include `headers_install`, selftests or userspace build coverage that includes the header, ioctl-number stability checks, and negative tests for nonzero padding, reserved flag bits, bad object-array strides, invalid VM ranges, and incompatible BO flag combinations.
