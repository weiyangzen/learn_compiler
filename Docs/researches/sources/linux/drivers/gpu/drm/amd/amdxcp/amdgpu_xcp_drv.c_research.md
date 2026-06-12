# Research: sources/linux/drivers/gpu/drm/amd/amdxcp/amdgpu_xcp_drv.c

## Purpose

This file implements a small AMD XCP platform DRM device allocator. It creates up to 64 synthetic platform devices, allocates a DRM render-capable device for each, tracks them globally, and exports helpers to allocate, free, or release all XCP DRM devices.

## Important APIs and Data Structures

- `struct xcp_device` embeds `struct drm_device` and stores the owning `struct platform_device`.
- `amdgpu_xcp_driver` is a minimal `drm_driver` with `DRIVER_GEM | DRIVER_RENDER`, name `amdgpu_xcp_drv`, and version `1.0`.
- `xcp_dev[MAX_XCP_PLATFORM_DEVICE]` stores active allocations and `pdev_num` tracks count.
- `xcp_mutex` serializes global allocation/free state.
- Exported functions are `amdgpu_xcp_drm_dev_alloc()`, `amdgpu_xcp_drm_dev_free()`, and `amdgpu_xcp_drv_release()`.

## Control Flow

Allocation locks `xcp_mutex`, checks the maximum, finds a free slot, registers a platform device named `amdgpu_xcp_<index>`, opens a devres group, allocates the embedded DRM device with `devm_drm_dev_alloc()`, stores the platform device and DRM pointer, increments the count, and returns the DRM device pointer. Failures unwind devres and platform-device registration.

Free locks the mutex, scans for the matching DRM pointer, then calls `free_xcp_dev()` for that index. `free_xcp_dev()` releases the devres group, unregisters the platform device, clears the slot, and decrements the count. `amdgpu_xcp_drv_release()` frees all active slots and is also invoked from module exit.

## Dependencies

The file depends on Linux module, init, export, platform device, and mutex guard helpers, plus DRM core allocation and driver structures. It includes its own header for exported prototypes.

## Integration Points

AMDGPU code can call `amdgpu_xcp_drm_dev_alloc()` when an XCP instance needs a DRM render node and `amdgpu_xcp_drm_dev_free()` when the instance is torn down. Module or driver shutdown can call `amdgpu_xcp_drv_release()` to clean all outstanding XCP devices.

## Risks

The global limit is fixed at 64 devices. `pdev_num` is `int8_t`, which works for 64 slots but is narrow for count arithmetic. The code assumes every allocated slot has a devres group and registered platform device. Consumers must not use a returned `struct drm_device *` after freeing it. Allocation does not register the DRM device here; a caller likely performs later DRM registration.

## Test and Build Signals

Build signals include successful linkage against DRM and platform-device APIs and exported symbols visible to AMDGPU. Runtime validation should allocate/free multiple XCP devices, verify slot reuse, verify cleanup on allocation failure, check release-all behavior, and confirm no leaked platform devices or devres allocations after module exit.
