# Research: sources/linux/drivers/gpu/drm/xe/xe_dma_buf.h

## Purpose
`xe_dma_buf.h` exposes Xe PRIME dma-buf import/export entry points to the DRM driver setup.

## Important APIs/data structures
The APIs are `struct dma_buf *xe_gem_prime_export(struct drm_gem_object *obj, int flags)` and `struct drm_gem_object *xe_gem_prime_import(struct drm_device *dev, struct dma_buf *dma_buf)`. The header includes `drm/drm_gem.h` for GEM object and DRM device declarations.

## Control flow
There is no runtime control flow in the header. It defines the function signatures used by the DRM driver PRIME hooks, while the implementation handles object validation, migration, and dynamic attachment.

## Dependencies
The header depends on DRM GEM types and the kernel dma-buf type. Implementation dependencies are intentionally hidden from consumers.

## Integration points
Driver ops that wire PRIME support include this header. Callers receive standard dma-buf or GEM-object pointers and negative `ERR_PTR()` values on failure.

## Risks
The API surface is small, so semantic compatibility rests on the implementation preserving DRM PRIME expectations: same-device import refcounting, proper attachment lifetime, and safe export rejection for unsupported BOs.

## Test/build signals
Build coverage comes from the driver ops table and `xe_dma_buf.c`. Runtime coverage is PRIME export/import tests and inter-driver dma-buf sharing.
