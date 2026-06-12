# Research: sources/linux/drivers/gpu/drm/i915/i915_ttm_buddy_manager.h

## Purpose
`i915_ttm_buddy_manager.h` declares the i915 TTM buddy resource type and manager API used by memory-region code.

## Important APIs/data structures
`struct i915_ttm_buddy_resource` embeds `struct ttm_resource`, a list of buddy blocks, allocation flags, visible page usage, and a `struct gpu_buddy *`. The helper `to_ttm_buddy_resource()` upcasts from TTM resource. Declared APIs cover manager init/fini, range reservation, visible size query, availability query, and a selftest-only visible-size override.

## Control flow
The header has inline upcast logic only. Users initialize a TTM manager for a memory type, allocate through TTM callbacks supplied by the C file, query availability, reserve fixed ranges, and finalize at teardown.

## Dependencies
It includes Linux list/types and DRM TTM resource definitions, and forward-declares TTM device/manager and GPU buddy types.

## Integration points
TTM memory-region initialization, scatterlist construction from buddy resources, and selftests include this header.

## Risks
Callers must only pass resources created by this manager to `to_ttm_buddy_resource()`. The `used_visible_size` field is part of manager accounting and must not be modified externally.

## Test/build signals
Compilation validates TTM type availability. Runtime behavior is tested through allocation/free/reserve paths in the C implementation and TTM memory tests.
