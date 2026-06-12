# Research: sources/linux/drivers/gpu/drm/i915/i915_query.h

## Purpose
`i915_query.h` declares the i915 query ioctl entry point. It is a small interface header used by DRM ioctl registration code and the query implementation.

## Important APIs/data structures
- Forward declares `struct drm_device` and `struct drm_file`.
- Declares `int i915_query_ioctl(struct drm_device *dev, void *data, struct drm_file *file);`.
- The signature matches standard DRM ioctl handlers where `data` points to a copied-in UAPI request object.

## Control flow
- This header has no runtime control flow.
- DRM ioctl dispatch code can include this header and call `i915_query_ioctl`; the implementation in `i915_query.c` handles item iteration and per-query dispatch.

## Dependencies
- Avoids heavy dependencies by using forward declarations only.
- The implementation supplies concrete dependencies on i915 internals and UAPI query structs.

## Integration points
- Included by `i915_query.c` for self-consistency and by external ioctl table code that needs the handler declaration.
- The declared function is the top-level integration point for userspace `DRM_IOCTL_I915_QUERY`.

## Risks
- The `void *data` contract depends on DRM core copying the correct UAPI struct before dispatch. Callers must pass a `struct drm_i915_query` compatible object.
- Because this header intentionally hides implementation details, misuse is only caught by ioctl-level tests and implementation validation.

## Test/build signals
- Build success verifies the declaration matches `i915_query.c`.
- Runtime query ioctl tests validate that callers using this declaration reach the correct implementation.
