# Research: sources/linux/drivers/gpu/drm/amd/amdxcp/amdgpu_xcp_drv.h

## Purpose

This header declares the AMD XCP DRM platform-device helper API implemented by `amdgpu_xcp_drv.c`.

## Important APIs and Data Structures

- `amdgpu_xcp_drm_dev_alloc(struct drm_device **ddev)` allocates a synthetic platform-backed DRM device and returns it through an out parameter.
- `amdgpu_xcp_drm_dev_free(struct drm_device *ddev)` releases one previously allocated XCP DRM device.
- `amdgpu_xcp_drv_release(void)` releases all tracked XCP DRM devices.
- The header forward-depends on `struct drm_device` being declared before use by includers.

## Control Flow

The header has no implementation flow. Callers allocate one device per XCP instance, keep the returned DRM pointer for registration or render-minor use, and eventually pass it back to free. Global shutdown can call release-all.

## Dependencies

The header only uses include guards and the `struct drm_device` type name. Includers must include an appropriate DRM header or have a forward declaration in scope.

## Integration Points

XCP-aware AMDGPU/KFD code includes this header to create and destroy DRM devices associated with GPU partitions. Topology code can later report the render minor from an XCP DRM device through KFD node properties.

## Risks

There is no ownership annotation in the declarations; callers must pair allocation and free and avoid double-free or stale-pointer use. Because `release()` frees all devices, it must be coordinated with any per-XCP teardown path.

## Test and Build Signals

Build success requires prototypes to match the C implementation and callers to see `struct drm_device`. Runtime coverage is through allocation/free/release-all tests in the implementation's consumers.
