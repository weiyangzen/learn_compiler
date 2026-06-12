# Research: sources/linux/drivers/gpu/drm/i915/selftests/mock_region.h

## Purpose
This header declares the mock memory-region factory used by i915 selftests.

## Important APIs/data structures
`mock_region_create()` takes an i915 device plus region start, size, minimum page size, IO start, and IO size, and returns an `intel_memory_region` pointer or an error pointer. It forward-declares `drm_i915_private` and `intel_memory_region`.

## Control flow
Selftests request a region with desired fake aperture/resource bounds and later release it through normal memory-region operations.

## Dependencies
It depends on Linux resource-size types through normal included context and exposes no implementation headers itself.

## Integration points
The implementation attaches to i915 memory-region and TTM code; the header is the boundary used by tests and mock device setup.

## Risks
Callers must check for `ERR_PTR()` returns. Passing unrealistic sizes or page constraints may exercise mock behavior that real regions would reject elsewhere.

## Test/build signals
Compilation verifies the interface. Runtime validation comes from tests creating and destroying mock regions and region-backed GEM objects.
