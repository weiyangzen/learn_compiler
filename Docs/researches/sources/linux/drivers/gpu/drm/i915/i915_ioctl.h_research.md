# Research: sources/linux/drivers/gpu/drm/i915/i915_ioctl.h

## Purpose
This header declares the small ioctl handler implemented in `i915_ioctl.c`.

## Important APIs and Data Structures
It forward-declares `struct drm_device` and `struct drm_file`, then declares `int i915_reg_read_ioctl(struct drm_device *dev, void *data, struct drm_file *file)`.

## Control Flow
There is no runtime control flow. The declaration allows the central i915 ioctl table to reference the handler.

## Dependencies
The header depends only on DRM forward declarations. Callers must include the real DRM headers if they need the full structures.

## Integration Points
It connects the implementation in `i915_ioctl.c` with the broader driver ioctl dispatch table.

## Risks
The handler signature must remain compatible with DRM ioctl dispatch. Any ABI change belongs in the ioctl table and userspace headers, not only here.

## Test/Build Signals
Successful compilation of the i915 ioctl table against this declaration is the primary build signal. Runtime behavior is covered by `i915_ioctl.c` tests.
