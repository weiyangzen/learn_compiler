# Research: sources/linux/drivers/gpu/drm/i915/selftests/mock_region.c

## Purpose
This file implements a mock i915 memory region backed by TTM resource helpers. It lets selftests create GEM objects in a fake region while still exercising region resource allocation and scatter-gather conversion paths.

## Important APIs/data structures
`mock_region_create()` allocates a mock memory-region instance ID and calls `intel_memory_region_create()`. `mock_region_obj_ops` provides object page acquisition, release, and memory-region release hooks. `mock_region_get_pages()` allocates a TTM resource and converts it to a refcounted sg table. `mock_object_init()` initializes the GEM object against the region.

## Control flow
Region creation reserves an instance from `i915->selftest.mock_region_instances`. Object initialization validates size, initializes private GEM storage, records offset/domains/cache coherency, and attaches the memory region. Page acquisition allocates region storage and installs pages; release drops the sg table and frees the resource. Region finalization tears down TTM and frees the instance ID.

## Dependencies
Dependencies include `i915_gem_region.h`, `intel_memory_region.h`, `intel_region_ttm.h`, DRM GEM private objects, scatterlist, and TTM placement.

## Integration points
The mock GEM device initializes the instance IDA used here, and GEM selftests can create objects that look region-backed.

## Risks
Size and page-size assumptions may hide hardware-specific placement behavior. Resource and sg-table cleanup must stay paired to avoid leaks.

## Test/build signals
Runtime signal is successful object page get/put cycles and region teardown without TTM or IDA warnings.
