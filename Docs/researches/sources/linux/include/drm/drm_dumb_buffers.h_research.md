# Research: sources/linux/include/drm/drm_dumb_buffers.h

## Purpose
`drm_dumb_buffers.h` declares a small helper for sizing dumb scanout buffers. Dumb buffers are simple linear buffers created for modesetting rather than GPU rendering.

## Important APIs/Data Structures
The header forward-declares `struct drm_device` and `struct drm_mode_create_dumb`. The single API is `drm_mode_size_dumb()`, which fills or validates dumb-buffer pitch and size using hardware pitch and size alignment constraints.

## Control Flow
A driver's `drm_driver.dumb_create` implementation can call `drm_mode_size_dumb()` after userspace supplies width, height, and depth. The helper calculates aligned pitch and total size before the backing GEM/TTM object is allocated.

## Dependencies
There are no included headers beyond the guard; all types are forward declarations. The actual argument structure comes from DRM mode IOCTL UAPI headers included by callers.

## Integration Points
It integrates with `drm_driver.dumb_create`, GEM DMA/shmem/VRAM dumb-create helpers, and framebuffer creation paths that wrap dumb buffers into KMS framebuffers.

## Risks
Incorrect alignment parameters can under-allocate scanout memory or produce unsupported pitches. Drivers still need to validate hardware limits and memory constraints beyond generic sizing.

## Test/Build Signals
Tests should cover dumb create with varied bpp/depth, pitch alignment, size alignment, overflow-size inputs, and later framebuffer creation from the returned handle.
