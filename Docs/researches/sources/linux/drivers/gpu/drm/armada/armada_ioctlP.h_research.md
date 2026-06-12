# Research: sources/linux/drivers/gpu/drm/armada/armada_ioctlP.h

## Purpose
`armada_ioctlP.h` declares private Armada DRM ioctl entry points for GEM buffer creation, mmap setup, and CPU writes.

## Important APIs/Data Structures
- `ARMADA_IOCTL_PROTO(name)` expands to an external ioctl prototype with the DRM ioctl signature.
- Declared handlers are `armada_gem_create_ioctl`, `armada_gem_mmap_ioctl`, and `armada_gem_pwrite_ioctl`.

## Control Flow
There is no executable control flow. The macro normalizes prototypes so ioctl registration code and implementations can share the same declaration style.

## Dependencies
It depends on DRM core types: `struct drm_device` and `struct drm_file`. Implementations live outside this header, while users include it to reference the handlers.

## Integration Points
`armada_overlay.c` includes this header along with core Armada headers, and the ioctl declarations integrate with the driver's GEM and userspace API layer.

## Risks
Because this is a private header, prototype drift between declarations and implementations would show up as build failures. The handlers expose userspace input surfaces, so their implementations need bounds and object validation.

## Test/Build Signals
Compile the Armada DRM driver and run ioctl/GEM allocation paths. Useful runtime signals include successful GEM create, mmap, and pwrite operations from DRM userspace tests.
