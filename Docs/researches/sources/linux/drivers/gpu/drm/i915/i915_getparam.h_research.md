# Research: sources/linux/drivers/gpu/drm/i915/i915_getparam.h

## Purpose
This header declares the legacy GETPARAM ioctl handler.

## Important APIs/Data Structures
- `int i915_getparam_ioctl(struct drm_device *dev, void *data, struct drm_file *file_priv)` handles `DRM_IOCTL_I915_GETPARAM`.
- `struct drm_device` and `struct drm_file` are forward declared.

## Control Flow
No control flow is implemented here. The DRM ioctl table calls the declared handler when userspace issues GETPARAM.

## Dependencies
The header intentionally avoids UAPI and DRM includes by forward declaring the required types.

## Integration Points
`i915_driver.c` includes this header for the ioctl table. The implementation in `i915_getparam.c` uses the UAPI data structure and driver feature helpers.

## Risks
Signature changes must be reflected in the DRM ioctl table. Because GETPARAM is legacy UABI, the handler declaration should remain stable.

## Test/Build Signals
Compilation of the ioctl table catches declaration drift. Runtime GETPARAM ioctl tests validate behavior.
