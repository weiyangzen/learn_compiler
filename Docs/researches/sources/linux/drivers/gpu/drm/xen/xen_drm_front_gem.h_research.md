# Research: sources/linux/drivers/gpu/drm/xen/xen_drm_front_gem.h

## Purpose
Declares GEM and PRIME helper APIs for the Xen DRM frontend.

## Important APIs/Data Structures
The header forward declares DRM, dma-buf, iosys, and SG table types. It exposes GEM creation, PRIME import, SG-table generation, page-array access, object free, and vmap/vunmap functions.

## Control Flow
There is no control flow. The main driver installs these functions into DRM callbacks and calls them during dumb-buffer and PRIME workflows.

## Dependencies
The header requires only forward declarations and `size_t` from surrounding includes. Full DRM and Linux memory APIs are used by the implementation.

## Integration Points
This header connects `xen_drm_front.c` and DRM callback setup to the GEM implementation. It also supplies KMS/framebuffer paths with access to backing pages through `xen_drm_front_gem_get_pages()`.

## Risks
The API returns raw page arrays owned by the GEM object; callers must not outlive the object or free the pages directly.

## Test/Build Signals
Compile validation covers callback prototype compatibility. Runtime validation comes from successful dumb buffer creation, PRIME import/export, mmap, and object destruction.
