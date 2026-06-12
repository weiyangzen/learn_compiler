# Research: sources/linux/drivers/gpu/drm/xe/xe_wait_user_fence.h

## Purpose
`xe_wait_user_fence.h` declares the Xe user-fence wait ioctl handler.

## Important APIs/data structures
- Declares `xe_wait_user_fence_ioctl(struct drm_device *dev, void *data, struct drm_file *file)`.
- Forward declares `struct drm_device` and `struct drm_file`.

## Control flow
- No implementation. The declared ioctl is implemented in `xe_wait_user_fence.c` and called from DRM ioctl dispatch.

## Dependencies
- Uses only forward declarations; concrete DRM/Xe types are required by implementation and callers.

## Integration points
- Included by ioctl dispatch code and the implementation file.
- Complements Xe sync/user-fence mechanisms used by VM binds and long-running workloads.

## Risks
- Minimal; signature drift would break ioctl dispatch or implementation linkage.

## Test/build signals
- Header guard `_XE_WAIT_USER_FENCE_H_` prevents duplicate declarations.
