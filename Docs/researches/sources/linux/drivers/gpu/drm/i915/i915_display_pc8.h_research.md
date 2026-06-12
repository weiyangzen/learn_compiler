# Research: sources/linux/drivers/gpu/drm/i915/i915_display_pc8.h

## Purpose
`i915_display_pc8.h` declares the i915 implementation of the display PC8 parent interface.

## Important APIs/Data Structures
- Declares `extern const struct intel_display_pc8_interface i915_display_pc8_interface`.
- Does not define the interface type; consumers need the display parent-interface header when accessing members.

## Control Flow
No runtime control flow exists in this header. It exposes the interface object implemented by `i915_display_pc8.c`.

## Dependencies
- Conceptually depends on `struct intel_display_pc8_interface`.
- Paired with `i915_display_pc8.c` for the implementation.

## Integration Points
- Used by display/i915 initialization code to wire PC8 block/unblock callbacks.

## Risks
- The extern declaration must stay synchronized with the implementation.
- Include users must have a complete interface type available if they dereference the object.

## Test/Build Signals
- Build/link success confirms symbol visibility.
- Runtime behavior is validated through the `i915_display_pc8.c` block/unblock paths.
