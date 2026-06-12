# Research: sources/linux/drivers/gpu/drm/i915/intel_step.h

## Purpose
Provides the minimal type and function contract for i915 platform stepping initialization and naming.

## Important APIs/data structures
`struct intel_step_info` contains separate `graphics_step` and `media_step` bytes. `intel_step_init()` populates runtime info, and `intel_step_name()` converts an `enum intel_step` to a short printable name.

## Control flow
This header has no executable control flow beyond declarations. It documents the key invariant for GMD conversion: stepping values are expected to have four numbered steps per letter.

## Dependencies
Includes Linux types and `drm/intel/step.h`, which supplies `enum intel_step` values and the `STEP_NAME_LIST` used by the implementation.

## Integration points
Included by the i915 stepping implementation and by other code that needs the normalized stepping API without depending on full implementation details.

## Risks
The fields are `u8`, so values must remain within the step enum range. Any change to external step numbering can break the GMD conversion contract called out here.

## Test/build signals
Build failures would show mismatches with the DRM step enum header. Runtime validation is mostly in `intel_step.c`, including warnings for unknown revisions.
