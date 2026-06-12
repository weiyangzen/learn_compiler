# Research: sources/linux/drivers/gpu/drm/i915/i915_gem_gtt.c

## Purpose
This file provides common GTT address-space placement and DMA mapping helpers for GEM objects. It prepares/finishes scatter-gather pages for device access and inserts or reserves DRM MM nodes in i915 address spaces with eviction fallback.

## Important APIs/Data Structures
- `i915_gem_gtt_prepare_pages()` maps an object's scatterlist for bidirectional DMA and can shrink other GEM objects if DMA remapping fails.
- `i915_gem_gtt_finish_pages()` unmaps DMA mappings and optionally delays for idle-map hardware issues.
- `i915_gem_gtt_reserve()` reserves a node at an exact offset, evicting overlaps if allowed.
- `i915_gem_gtt_insert()` finds a suitable free hole or evicts to create one.
- `I915_COLOR_UNEVICTABLE` marks non-VMA nodes that eviction cannot remove.
- Placement behavior is controlled by `PIN_*` flags from `i915_gem_gtt.h`.

## Control Flow
Page preparation repeatedly calls `dma_map_sg_attrs()` with skip-sync/no-kernel-map/no-warn attributes. On failure, it invokes `i915_gem_shrink()` for bound and unbound objects and retries until no more pages can be purged, then returns `-ENOSPC`.

Exact reservation validates alignment, size, range, aliasing-PPGTT exclusion, and unallocated node state. It tries `drm_mm_reserve_node()`. If the range is occupied and eviction is allowed, it calls `i915_gem_evict_for_node()` and retries the reservation.

General insertion validates constraints, selects a DRM MM insert mode (`BEST`, `HIGHEST`, or `LOW`), normalizes small alignments to zero, and tries direct insertion. If that fails and eviction is allowed, it first picks a random aligned offset and tries exact reservation there. If random replacement fails and searching is allowed, it calls `i915_gem_evict_something()` and inserts with `DRM_MM_INSERT_EVICT`.

## Dependencies
The file depends on DMA mapping APIs, i915 shrinker behavior, DRM MM, random number generation, GTT page constants, eviction helpers, GT request retirement indirectly through eviction, tracepoints, scatterlist iteration helpers, and vGPU constraints in included code.

## Integration Points
VMA pin/bind code uses these helpers to allocate GTT virtual address space. GEM object backing-store setup uses prepare/finish pages around page pinning. Eviction functions from `i915_gem_evict.c` are the fallback when direct placement fails.

## Risks
Placement must obey page alignment, range bounds, cache coloring, and aliasing-PPGTT restrictions. Random replacement is a performance heuristic; removing it can make aperture pressure pathological. DMA remap failure recovery depends on shrinker progress and must not shrink the object currently being mapped. `do_idle_maps` delay is a workaround and not a full submission barrier.

## Test/Build Signals
Selftests are included under `CONFIG_DRM_I915_SELFTEST`. Runtime signals include successful VMA binding under fragmented address spaces, fixed-offset softpin behavior, DMA mapping under swiotlb pressure, shrinker-assisted retry, and no placement outside requested ranges.
