# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_lmem.c

## Purpose

This file provides helpers for GEM objects resident in local memory, including WC IO mapping, residency checks, object creation in LMEM, and creation from initial data.

## Important APIs and Data Structures

Important functions are `i915_gem_object_lmem_io_map()`, `i915_gem_object_is_lmem()`, `__i915_gem_object_create_lmem_with_ps()`, `i915_gem_object_create_lmem_from_data()`, and `i915_gem_object_create_lmem()`.

The functions operate on `struct drm_i915_gem_object`, `struct drm_i915_private`, and `struct intel_memory_region`. Object region state is read through `obj->mm.region`, and DMA addresses come from `i915_gem_object_get_dma_address()`.

## Control Flow

`i915_gem_object_lmem_io_map()` asserts contiguous backing, translates a page DMA address into a memory-region-relative offset, and maps it write-combined through the region `io_mapping`.

`i915_gem_object_is_lmem()` reads the current memory region and checks whether it is local memory. Under lockdep, migratable and evictable objects must be held because residency can change.

LMEM creation wrappers call `i915_gem_object_create_region()` against `i915->mm.regions[INTEL_REGION_LMEM_0]`. The `_with_ps` variant forwards an explicit page size. The `_from_data` variant creates a contiguous LMEM object, pins a WC kernel map, copies the initial data, flushes the map, releases it, and returns the object.

## Dependencies

The file depends on the memory-region layer, GEM region creation, object mapping helpers, DMA-address lookup, Linux IO mapping APIs, and platform object state from `i915_drv.h`.

## Integration Points

Display pinning in `i915_gem_domain.c` requires framebuffer objects to be LMEM when LMEM exists. Object code uses LMEM residency and placement checks for migration decisions. Firmware, context, or other driver data can use `i915_gem_object_create_lmem_from_data()` for initialized local-memory buffers.

## Risks

Calling `i915_gem_object_lmem_io_map()` on non-contiguous objects violates the asserted contract. Residency checks on migratable, evictable objects are only meaningful while locked or pinned. `_with_ps` can request a page size smaller than the region minimum, which the comment warns can make the object impossible to insert into a GTT.

## Test and Build Signals

Build coverage validates memory-region and object-helper signatures. Runtime signals include LMEM allocation tests, migration tests, display framebuffer placement checks, and map/copy/flush tests for initialized LMEM objects.
