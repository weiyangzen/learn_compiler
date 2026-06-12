# Research: sources/linux/drivers/gpu/drm/i915/display/intel_colorop.h

## Purpose
`intel_colorop.h` declares the helper API for managing i915-specific DRM color operation wrappers.

## Important APIs/Data Structures
- Declares `to_intel_colorop()`, `intel_colorop_alloc()`, `intel_colorop_create()`, and `intel_colorop_destroy()`.
- Forward declares `enum intel_color_block`, `struct drm_colorop`, and `struct intel_colorop`.

## Control Flow
- Pipeline construction includes this header to allocate colorops and pass `intel_colorop_destroy()` as the DRM destroy callback.
- Consumers use `intel_colorop_create()` instead of raw allocation so the block ID is initialized.

## Dependencies
- Relies on `intel_display_types.h` in implementation files for the concrete wrapper type.
- Relies on DRM colorop definitions where callers pass real `struct drm_colorop` pointers.

## Integration Points
- Public to the i915 display color pipeline implementation.
- Paired with `intel_color_pipeline.c`, which maps `enum intel_color_block` values to DRM colorop object types.

## Risks
- The header only forward declares `enum intel_color_block`; callers must include a definition before passing concrete enum values.
- Lifetime ownership is implicit: objects created here are freed through the DRM colorop destroy callback.

## Test/Build Signals
- Build failures reveal signature drift with implementation or pipeline callers.
- Runtime coverage comes through color pipeline property initialization and teardown.
