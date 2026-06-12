# Research: sources/linux/drivers/gpu/drm/i915/intel_region_ttm.h

## Purpose
This header declares the i915-to-TTM region integration API for device setup, memory-region manager setup, resource conversion, resource freeing, and selftest resource allocation.

## Important APIs/Data Structures
- Forward declarations for `drm_i915_private`, `intel_memory_region`, `ttm_resource`, and `ttm_device_funcs`.
- Device functions: `intel_region_ttm_device_init()` and `intel_region_ttm_device_fini()`.
- Region functions: `intel_region_ttm_init()` and `intel_region_ttm_fini()`.
- Resource helpers: `intel_region_ttm_resource_to_rsgt()` and `intel_region_ttm_resource_free()`.
- Type helper: `intel_region_to_ttm_type()`.
- Driver callback accessor: `i915_ttm_driver()`.
- Selftest-only `intel_region_ttm_resource_alloc()`.

## Control Flow
Consumers initialize the TTM device, initialize each TTM-backed memory region, convert allocated resources to sg tables for GEM/GTT use, free resources through the region manager, then finalize regions before finalizing the TTM device.

## Dependencies
- Includes `linux/types.h` and `i915_selftest.h`.
- Relies on TTM resource types and i915 memory-region definitions supplied by implementation users.

## Integration Points
- Included by `intel_memory_region.c`, GEM TTM backends, and selftests.
- The selftest declaration is conditionally visible to match implementation availability.
- `i915_ttm_driver()` links this region layer to the broader GEM TTM driver callbacks.

## Risks
- Call order is important: per-region init assumes the device-level TTM state exists.
- Callers must pair resource allocation/conversion/free with the correct region.
- Selftest-only APIs should not become production dependencies.

## Test/Build Signals
- Conditional selftest declaration catches accidental production use at compile time.
- Link-time checking catches implementation/header signature drift.
