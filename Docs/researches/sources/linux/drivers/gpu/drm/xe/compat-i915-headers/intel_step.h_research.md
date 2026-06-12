# Research: sources/linux/drivers/gpu/drm/xe/compat-i915-headers/intel_step.h

## Purpose
This header maps the i915 `intel_step` naming used by shared display code onto Xe stepping types.

## Important APIs/data structures
- It includes `xe_step_types.h`.
- `#define intel_step xe_step_info` aliases the i915 type name to Xe's stepping information type.

## Control flow
There is no runtime logic. The preprocessor type alias lets shared code compile against Xe structures.

## Dependencies
It depends on Xe's `xe_step_types.h` providing `struct xe_step_info` or the related type expected by users.

## Integration points
Shared Intel display code can refer to `intel_step` while Xe supplies platform stepping data from its own device model.

## Risks
The macro alias is textual and broad. If a future include needs both i915 and Xe step types in the same translation unit, the alias could obscure type mismatches.

## Test/build signals
Build coverage is shared display code compiling with Xe stepping data. Runtime validation comes from platform workarounds and display feature checks using correct stepping information.
