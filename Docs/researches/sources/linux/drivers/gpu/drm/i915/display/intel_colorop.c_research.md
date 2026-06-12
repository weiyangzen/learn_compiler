# Research: sources/linux/drivers/gpu/drm/i915/display/intel_colorop.c

## Purpose
`intel_colorop.c` provides allocation, conversion, creation, and destruction helpers for i915-specific wrappers around DRM color operations.

## Important APIs/Data Structures
- `to_intel_colorop(struct drm_colorop *colorop)` returns the containing `struct intel_colorop`.
- `intel_colorop_alloc()` allocates zeroed storage for an i915 colorop and returns `ERR_PTR(-ENOMEM)` on failure.
- `intel_colorop_create(enum intel_color_block id)` allocates a colorop and stores the hardware block ID.
- `intel_colorop_destroy(struct drm_colorop *colorop)` cleans up the DRM colorop and frees the i915 wrapper.
- `struct intel_colorop` is declared in `intel_display_types.h` and contains `base` plus i915-specific `id`.

## Control Flow
- Pipeline code calls `intel_colorop_create()` for each hardware color block it wants to expose.
- The DRM colorop initializer fills in `colorop->base`; if later cleanup is needed, `intel_colorop_destroy()` calls `drm_colorop_cleanup()` and frees the wrapper.
- `to_intel_colorop()` is used by destroy and any future code needing access to the i915 wrapper.

## Dependencies
- Includes `intel_colorop.h` for declarations and `intel_display_types.h` for `struct intel_colorop`.
- Uses kernel allocation helpers `kzalloc_obj()`, `kfree()`, `ERR_PTR()`, and `IS_ERR()`.
- Uses DRM colorop cleanup.

## Integration Points
- Used by `intel_color_pipeline.c` to build plane color pipelines.
- Destroy hook is registered in `struct drm_colorop_funcs`, tying DRM object lifetime to i915 allocation lifetime.

## Risks
- Passing a non-i915 `drm_colorop` to `to_intel_colorop()` or destroy would produce invalid container conversion.
- `intel_colorop_destroy()` assumes the DRM object was initialized enough for `drm_colorop_cleanup()`.
- Future fields added to `struct intel_colorop` may need initialization in `intel_colorop_create()`.

## Test/Build Signals
- Compile coverage catches type and declaration drift.
- Runtime allocation-failure testing of color pipeline creation should verify `ERR_PTR(-ENOMEM)` propagation and destroy cleanup.
