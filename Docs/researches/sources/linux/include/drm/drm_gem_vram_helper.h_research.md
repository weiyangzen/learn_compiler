# Research: sources/linux/include/drm/drm_gem_vram_helper.h

## Purpose
`drm_gem_vram_helper.h` defines GEM/TTM helpers for simple devices with dedicated VRAM. It covers VRAM-backed GEM objects, plane prepare/cleanup callbacks, driver ops, VRAM memory manager setup, and mode validation.

## Important APIs/Data Structures
Placement flags include system, VRAM, and top-down. `struct drm_gem_vram_object` embeds a TTM BO, current `iosys_map`, vmap use count, TTM placement, and two placement entries. Helpers convert from TTM BO or GEM object to VRAM object, create/put objects, get VRAM offset, vmap/vunmap, fill dumb-create args, implement driver dumb create, prepare/cleanup plane framebuffer, and define `DRM_GEM_VRAM_PLANE_HELPER_FUNCS` and `DRM_GEM_VRAM_DRIVER`. `struct drm_vram_mm` stores base, size, and TTM device. APIs include debugfs init, `drmm_vram_helper_init()`, and `drm_vram_helper_mode_valid()`.

## Control Flow
Drivers initialize VRAM MM on the DRM device, create VRAM GEM objects for dumb buffers or framebuffers, use plane helper callbacks to pin or prepare scanout, vmap when CPU access is needed, and clean up after scanout. Mode validation can reject modes exceeding available VRAM constraints.

## Dependencies
It includes DRM file, GEM, GEM TTM helper, ioctl, modes, TTM BO and placement headers, plus container and iosys-map headers.

## Integration Points
It integrates with TTM memory management, GEM object handling, DRM driver ops, plane helper callbacks, debugfs, mode validation, and `drm_device.vram_mm`.

## Risks
VRAM objects can be evicted to system memory, so scanout paths must pin/prepare correctly. vmap and pin operations are reference-counted and must be balanced. Dedicated-memory size and pitch alignment must be validated to avoid modes that cannot fit. The helper is tuned for simple framebuffer devices, not complex GPU memory managers.

## Test/Build Signals
Tests should cover VRAM MM init, dumb create/fill sizing, object create/put, vmap/vunmap nesting, plane prepare/cleanup, mode validation against VRAM size, debugfs init, and eviction/pinning interactions.
