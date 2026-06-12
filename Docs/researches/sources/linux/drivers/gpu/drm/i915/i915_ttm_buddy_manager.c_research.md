# Research: sources/linux/drivers/gpu/drm/i915/i915_ttm_buddy_manager.c

## Purpose
`i915_ttm_buddy_manager.c` implements a TTM resource manager backed by the Linux GPU buddy allocator. It manages address-space allocations for i915 memory regions, including CPU-visible accounting and reserved ranges.

## Important APIs/data structures
Public functions are `i915_ttm_buddy_man_init()`, `i915_ttm_buddy_man_fini()`, `i915_ttm_buddy_man_reserve()`, `i915_ttm_buddy_man_visible_size()`, `i915_ttm_buddy_man_avail()`, and selftest-only `i915_ttm_buddy_man_force_visible_size()`. Private `struct i915_ttm_buddy_manager` extends `ttm_resource_manager` with `gpu_buddy`, reserved block list, mutex, visible size/availability, visible reserved count, and default page size.

## Control flow
Allocation builds an `i915_ttm_buddy_resource`, translates TTM placement flags into buddy allocation flags, checks size/alignment/visible constraints, allocates blocks, computes visible pages used, and returns a TTM resource. Freeing releases buddy blocks and restores visible availability. Init creates the buddy allocator, initializes the TTM manager, and registers it with TTM. Fini disables the manager, evicts all resources, unregisters, frees reserved blocks, checks visible accounting, and destroys state. Reserve allocates fixed ranges into the reserved list and updates visible accounting.

## Dependencies
It depends on Linux GPU buddy, DRM buddy printing, DRM/TTM resource and BO APIs, slab allocation, and `i915_gem.h`.

## Integration points
I915 TTM memory-region setup, eviction, placement compatibility checks, scatterlist conversion, and debugfs/printer reporting depend on this manager.

## Risks
Visible BAR accounting is subtle, especially for allocations crossing visible/unmappable boundaries. Incorrect reservation or free accounting can cause false ENOSPC or overcommit. Fini can fail if eviction cannot remove all resources.

## Test/build signals
Build validates TTM API compatibility. Runtime signals include allocation errors, debug printer output, WARN on visible accounting mismatch, and selftest force-visible-size coverage.
