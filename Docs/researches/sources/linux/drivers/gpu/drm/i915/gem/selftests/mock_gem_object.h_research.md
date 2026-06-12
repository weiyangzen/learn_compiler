# Research: sources/linux/drivers/gpu/drm/i915/gem/selftests/mock_gem_object.h

## Purpose
This header defines a minimal mock GEM object wrapper for selftests.

## Important APIs/Data Structures
`struct mock_object` contains a single embedded `struct drm_i915_gem_object base`, allowing tests to allocate or cast mock objects while preserving normal GEM object layout.

## Control Flow
There is no executable control flow in this header.

## Dependencies
It includes `gem/i915_gem_object_types.h` for the GEM object definition.

## Integration Points
The structure provides a simple extension point for mock object implementations that need to embed the production GEM base object.

## Risks
The wrapper adds no extra state, so any mock behavior must come from object ops or surrounding test code. Layout assumptions require `base` to remain the first and only member for straightforward embedding semantics.

## Test/Build Signals
Build signals are successful inclusion wherever mock GEM objects are needed. Runtime signals depend on tests that instantiate objects using this wrapper.
