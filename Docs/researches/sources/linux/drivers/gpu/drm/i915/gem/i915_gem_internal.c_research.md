# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_internal.c

## Purpose

This file implements volatile internal GEM objects backed by kernel-allocated pages. These objects are for private driver data that only needs valid contents while pinned and active, such as hardware interface buffers, not for userspace-visible persistent GEM storage.

## Important APIs and Data Structures

The public creators are `i915_gem_object_create_internal()` and `__i915_gem_object_create_internal()`. Backing-store operations are provided by `i915_gem_object_internal_ops`, whose `get_pages` callback is `i915_gem_object_get_pages_internal()` and `put_pages` callback is `i915_gem_object_put_pages_internal()`.

The backing representation is a dynamically allocated `struct sg_table` filled with compound pages where possible. Object fields initialized here include `mem_flags`, volatile allocation flag, `read_domains`, `write_domain`, and cache coherency state.

## Control Flow

Creation checks nonzero page-aligned size, allocates a GEM object, initializes it as a private DRM GEM object, attaches internal ops, marks it struct-page backed and volatile, sets initial CPU read/write domains, and selects LLC or uncached coherency based on platform support.

Page population computes page count, maximum DMA segment size, and allocation order. It allocates an sg table, then fills it with the largest feasible page orders, backing off on allocation failures. After population, `i915_gem_gtt_prepare_pages()` DMA-maps/prepares the table. If DMA mapping fails with large segments, the code retries with single-page segments. Put-pages finishes GTT mapping, frees pages and sg table, clears dirty state, and restarts CPU write-domain tracking.

## Dependencies

The implementation depends on Linux scatterlist/page allocation APIs, i915 GTT page preparation, object initialization helpers, scatterlist segment sizing, platform checks for 965 DMA32 limits, and cache coherency helpers.

## Integration Points

Internal objects use the generic GEM object lifetime and VMA binding path but with this custom volatile backing store. They are consumed by subsystems that need temporary pinned buffers and can repopulate contents after shrinker discard.

## Risks

Allocation order fallback must preserve sg table correctness and avoid leaking partially allocated pages. Objects are explicitly volatile, so users must not expect content persistence after unpinning or shrinker activity. The 965 DMA32 handling is a platform-specific constraint; removing it could break relocation on those devices.

## Test and Build Signals

Build signals include object ops signature checks and scatterlist helpers. Runtime signals include internal buffer allocation tests, shrinker stress, DMA mapping failure fallback, and platform tests on systems with restricted DMA addressing.
