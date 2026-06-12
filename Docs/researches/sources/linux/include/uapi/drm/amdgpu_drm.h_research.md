# Research: sources/linux/include/uapi/drm/amdgpu_drm.h

## Purpose
This header defines the public DRM UAPI for the AMDGPU driver. It exposes AMDGPU-specific ioctl numbers, GEM buffer management, GPU virtual address mapping, command submission, synchronization, context control, scheduling, user queues, and hardware/device query structures.

## Important APIs and Data Structures
The ioctl range starts at `DRM_AMDGPU_GEM_CREATE` and extends through `DRM_AMDGPU_GEM_LIST_HANDLES`, with `DRM_IOCTL_AMDGPU_*` macros built from `DRM_COMMAND_BASE`. Major object families include `union drm_amdgpu_gem_create`, `union drm_amdgpu_bo_list`, `union drm_amdgpu_ctx`, `union drm_amdgpu_cs`, `union drm_amdgpu_wait_cs`, `union drm_amdgpu_wait_fences`, `union drm_amdgpu_vm`, `union drm_amdgpu_fence_to_handle`, and `union drm_amdgpu_userq`.

Important constants define GEM memory domains (`CPU`, `GTT`, `VRAM`, on-chip domains, doorbells), GEM creation flags, context operations and priority levels, VM map/unmap operations, page permissions and memory types, command chunk IDs, hardware IP classes, IB flags, info query IDs, VRAM types, GPU families, tiling bitfield helpers, and sync object/fence conversion modes.

## Control Flow
The userspace flow is ioctl-driven. Applications create GEM objects, optionally create BO lists and contexts, map GEMs into GPU VAs, submit command streams as chunks, wait on fences or sync objects, query device capabilities through `AMDGPU_INFO_*`, and tear down handles. Newer user queue ioctls create firmware-visible queues and use signal/wait structures around queue fences.

## Dependencies
The header includes `drm.h` for base DRM ioctl encoding and common types. It depends on Linux UAPI integer typedefs, the DRM command range, and C++ `extern "C"` guards for C++ consumers.

## Integration Points
It is consumed by Mesa, libdrm, compute runtimes, Vulkan/OpenGL drivers, media stacks, profiling tools, and test programs. In-kernel integration is through the AMDGPU DRM ioctl table, GEM/TTM memory management, GPUVM, scheduler, syncobj, firmware, and hardware IP discovery paths.

## Risks
This is a large ABI surface. Ioctl numbers, struct layouts, union member sizes, flag meanings, and reserved padding must remain compatible. Pointer fields are passed as `__u64` user addresses and require careful 32-bit/64-bit handling. Query and command chunk extensibility depends on userspace checking returned capabilities instead of assuming every flag or IP block exists. Privileged priorities, secure queues, encrypted/TMZ buffers, and userptr registration have security and validation risk.

## Test and Build Signals
Signals include UAPI compilation, libdrm and Mesa builds, AMDGPU kernel selftests, IGT tests, command submission and syncobj tests, GPUVM mapping tests, buffer migration/residency tests, Vulkan/OpenGL conformance coverage, and 32-bit compat ioctl tests.
