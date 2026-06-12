# Research: sources/linux/include/uapi/drm/armada_drm.h

## Purpose
This header defines the small DRM UAPI for the Armada driver. It exposes GEM buffer creation, mmap offset retrieval, and CPU-side buffer writes through driver-specific ioctls.

## Important APIs and Data Structures
Driver ioctl IDs are `DRM_ARMADA_GEM_CREATE`, `DRM_ARMADA_GEM_MMAP`, and `DRM_ARMADA_GEM_PWRITE`. `ARMADA_IOCTL(dir, name, str)` builds ioctl numbers from `DRM_COMMAND_BASE` and a `struct drm_armada_*` type.

`struct drm_armada_gem_create` carries a returned GEM handle and requested size. `struct drm_armada_gem_mmap` accepts a handle and returns mapping offset, size, and address-related information. `struct drm_armada_gem_pwrite` carries a user pointer, GEM handle, write offset, and write size.

## Control Flow
Userspace creates a GEM object, obtains mapping information if it needs to map the object, and can write data into the object through the pwrite ioctl. The flow is direct ioctl dispatch with no unions or nested command buffers in this header.

## Dependencies
It includes `drm.h` for base DRM types and ioctl macros. It uses Linux UAPI fixed-width integer types and C++ linkage guards.

## Integration Points
The structs integrate with the Armada DRM driver's GEM implementation and with DRM core handle management. Userspace graphics stacks or tests include this header to allocate and update driver buffers.

## Risks
The pwrite pointer is a userspace address and must be validated by the driver. The `gem_pwrite` structure has three 32-bit fields after a 64-bit pointer, so size and alignment should be checked on compat paths. Ioctl numbers are sparse, with `0x01` unused, so new commands must not reuse historical gaps unless the driver contract allows it.

## Test and Build Signals
Signals include UAPI compilation, Armada DRM build tests, GEM create/mmap/pwrite tests, libdrm or IGT coverage where available, and 32-bit compat ioctl layout checks.
