# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_lmem.h

## Purpose

This header declares the LMEM-specific GEM object helper API. It lets other i915 code query local-memory residency, map contiguous LMEM objects through IO space, and create LMEM-backed objects.

## Important APIs and Data Structures

The declarations expose `i915_gem_object_lmem_io_map()`, `i915_gem_object_is_lmem()`, `i915_gem_object_create_lmem_from_data()`, `__i915_gem_object_create_lmem_with_ps()`, and `i915_gem_object_create_lmem()`. Types are forward-declared for `struct drm_i915_private`, `struct drm_i915_gem_object`, and `struct intel_memory_region`.

## Control Flow

The header itself has no runtime flow. Its prototypes define the split between simple LMEM allocation, page-size-controlled allocation, data-initialized allocation, residency query, and IO mapping.

## Dependencies

It includes `<linux/types.h>` for `size_t`, `resource_size_t`, and related type use. Implementations include memory-region, GEM-region, and IO-mapping definitions.

## Integration Points

Display code, object migration code, and any subsystem allocating device-local buffers use this API. The IO-map helper is for lower-level paths that need CPU access to LMEM through WC mappings.

## Risks

The API exposes low-level allocation flags and page-size control; callers must understand region page-size and contiguity constraints. `i915_gem_object_is_lmem()` may require object locking for migratable objects, as documented in the implementation.

## Test and Build Signals

Compile coverage checks prototype consistency. Runtime coverage comes from LMEM object creation, residency, migration, and display framebuffer tests.
