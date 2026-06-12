# Research: sources/linux/include/drm/drm_fbdev_shmem.h

## Purpose
`drm_fbdev_shmem.h` provides the fbdev probe hook macro for DRM drivers using GEM shmem-backed buffers.

## Important APIs/Data Structures
When fbdev emulation is enabled, `drm_fbdev_shmem_driver_fbdev_probe()` is declared. `DRM_FBDEV_SHMEM_DRIVER_OPS` assigns this function to `drm_driver.fbdev_probe`; otherwise the macro assigns NULL.

## Control Flow
Drivers include the macro in their driver ops. During fbdev setup, the fb helper calls the probe callback to allocate an fbdev framebuffer using shmem GEM helper behavior.

## Dependencies
It forward-declares `drm_fb_helper` and `drm_fb_helper_surface_size` and is controlled by `CONFIG_DRM_FBDEV_EMULATION`.

## Integration Points
It integrates with `drm_fb_helper`, `drm_driver.fbdev_probe`, shmem GEM allocation, and generic fbdev emulation.

## Risks
The macro is configuration-sensitive. Drivers must still provide compatible GEM shmem object functions and CPU mapping behavior expected by fbdev writes.

## Test/Build Signals
Build with and without fbdev emulation. Runtime tests include fbdev setup on shmem drivers, damage flushing, mmap/CPU access paths, and teardown while buffers are mapped.
