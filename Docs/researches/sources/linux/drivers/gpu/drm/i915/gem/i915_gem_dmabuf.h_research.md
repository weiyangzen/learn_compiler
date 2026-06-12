# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_dmabuf.h

## Purpose
`i915_gem_dmabuf.h` declares the i915 PRIME dma-buf import/export entry points.

## Important APIs/Data Structures
- `i915_gem_prime_import(struct drm_device *dev, struct dma_buf *dma_buf)` imports a dma-buf as a DRM GEM object.
- `i915_gem_prime_export(struct drm_gem_object *gem_obj, int flags)` exports an i915 GEM object as a dma-buf.
- Forward declarations cover `drm_gem_object`, `drm_device`, and `dma_buf`.

## Control Flow
No executable logic is implemented in the header.

## Dependencies
- The implementation depends on Linux dma-buf and i915 GEM object internals.
- The header itself is intentionally minimal and does not include heavy DRM or dma-buf headers.

## Integration Points
- Included by DRM PRIME hook wiring and the implementation file.
- Exposes the boundary between generic DRM GEM PRIME helpers and i915-specific object/cache/migration behavior.

## Risks
- Import/export behavior is much richer than the header suggests; callers must follow DRM PRIME ownership and reference rules.
- Signature changes affect driver hook registration and PRIME interoperability.

## Test/Build Signals
- Compile coverage validates hook signatures.
- Functional validation is through PRIME/dma-buf selftests and cross-device sharing tests.
