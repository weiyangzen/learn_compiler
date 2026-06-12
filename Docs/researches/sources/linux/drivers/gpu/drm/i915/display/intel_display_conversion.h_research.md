# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_conversion.h

## Purpose
This header declares transitional conversion helpers for obtaining `struct intel_display` from other display-adjacent object roots.

## Important APIs/Data Structures
- Forward declarations for `struct drm_device` and `struct intel_display`.
- `struct intel_display *__drm_to_display(struct drm_device *drm)`.

## Control Flow
The header contains no executable flow. It exposes the conversion function implemented in `intel_display_conversion.c` and intentionally keeps the interface minimal.

## Dependencies
- No included headers; it relies on forward declarations to keep inclusion cost low.
- The implementation depends on the generic display-member layout from DRM/Intel helper headers.

## Integration Points
- Included by code that cannot directly access i915-private or xe-private containers but still needs display-private state.
- Part of a migration layer while display code is separated from a single parent driver representation.

## Risks
- The helper name is explicitly internal (`__drm_to_display`), so widespread use would increase dependency on a transitional abstraction.
- Incorrect use outside compatible Intel DRM device containers is unsafe because the implementation is layout-based.

## Test/Build Signals
- Header self-consistency is covered by normal C compilation.
- The strongest validation is that both i915 and xe parent layouts continue satisfying the conversion helper's static layout assumptions.
