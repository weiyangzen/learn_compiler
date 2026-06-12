# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_conversion.c

## Purpose
This source file provides a transitional conversion helper from `struct drm_device` to `struct intel_display`. It exists to bridge display code shared between i915 and xe-style device containers.

## Important APIs/Data Structures
- `__drm_to_display(struct drm_device *drm)`: returns the `intel_display` pointer associated with a DRM device.
- `struct __intel_generic_device`: imported from `<drm/intel/display_member.h>` and used as the common container layout.

## Control Flow
`__drm_to_display()` computes the generic device container with `container_of(drm, struct __intel_generic_device, drm)` and returns `d->display`. There is no branching or ownership transfer; the helper assumes the caller provides a valid embedded DRM device.

## Dependencies
- `<drm/intel/display_member.h>` supplies `struct __intel_generic_device` and the layout contract referenced by the comment.
- `intel_display_conversion.h` declares the helper for external users.

## Integration Points
- Used by transitional display code that starts with a DRM device pointer but needs the display-private aggregate.
- The helper is tied to both `struct drm_i915_private` and `struct xe_device` having compatible relative offsets for `drm` and `display`.

## Risks
- The conversion is layout-sensitive; any parent-device layout change must keep the static assertions described by `INTEL_DISPLAY_MEMBER_STATIC_ASSERT()` valid.
- It performs no null checks or runtime type checks, so misuse with a non-compatible DRM container will produce invalid memory access.

## Test/Build Signals
- Compile-time layout assertions in the display-member infrastructure are the primary signal.
- Link coverage comes from any code path using `__drm_to_display()` through `intel_display_conversion.h`.
