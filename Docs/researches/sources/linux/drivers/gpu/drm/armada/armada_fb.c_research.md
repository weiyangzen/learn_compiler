# Research: sources/linux/drivers/gpu/drm/armada/armada_fb.c

## Purpose
Implements Armada framebuffer object creation and DRM framebuffer callbacks, mapping DRM pixel formats to Armada hardware format/config bits and validating GEM backing for scanout.

## Important APIs/Data Structures
- `struct armada_framebuffer` wraps `struct drm_framebuffer` with hardware `fmt` and `mod` bytes.
- `armada_framebuffer_create()` maps pixel formats, fills framebuffer metadata, initializes the DRM framebuffer, and takes a GEM reference.
- `armada_fb_create()` is the mode-config framebuffer creation callback.
- `armada_fb_funcs` uses GEM framebuffer destroy and handle creation helpers.

## Control Flow
`armada_fb_create()` logs the requested mode, rejects multi-plane framebuffers backed by different GEM handles, looks up the GEM object, maps imported DMA-bufs if needed, requires a valid device-mapped address, and delegates to `armada_framebuffer_create()`. The creation helper translates the DRM format into hardware format and config bits, allocates the wrapper, fills the DRM framebuffer struct, initializes it with DRM core, and keeps its own GEM reference.

## Dependencies
- DRM modeset helper, FourCC, GEM framebuffer helper, and print APIs.
- Armada GEM object lookup/import mapping and hardware format bits.
- Shared pitch and private structures from `armada_drm.h`.

## Integration Points
- Registered as `fb_create` in `armada_drv.c`.
- Plane programming reads `armada_framebuffer` fields to configure hardware.
- Imported PRIME buffers are mapped through `armada_gem_map_import()` before scanout.

## Risks
- The driver supports multi-plane formats only when all planes use the same GEM handle, which constrains YUV layouts.
- Framebuffer creation requires `obj->mapped`; shmem objects from private create ioctl are not scanout-ready unless backed/mapped appropriately.
- Format translation is manual; missing formats are rejected with `-EINVAL`.

## Test/Build Signals
- Runtime signals include successful `ADDFB2` for supported RGB/YUV/C8 formats and clear `DRM_ERROR` logs for invalid backing.
- Imported DMA-buf scanout should fail for scattered or undersized mappings through GEM import checks.
