# Research: sources/linux/drivers/gpu/drm/i915/gem/selftests/huge_gem_object.c

## Purpose
This selftest helper creates synthetic GEM objects whose advertised DMA size can be much larger than the real set of allocated physical pages. It lets tests exercise huge object/GTT paths without allocating the full physical memory footprint.

## Important APIs/Data Structures
The public factory is `huge_gem_object()`. The object ops are `huge_get_pages()` and `huge_put_pages()`, with `huge_free_pages()` for cleanup. The helper stores the real physical allocation size in `obj->scratch` and the advertised object/DMA size in `obj->base.size`.

## Control Flow
Creation validates nonzero aligned physical and DMA sizes, ensures physical size does not exceed DMA size, allocates a GEM object, initializes private GEM state, marks it struct-page backed, sets CPU domains and cache coherency, and records the real physical size. Page acquisition allocates an SG table for the full advertised page count, allocates real pages only for `phys_size`, and if the DMA size is larger, repeats references to the real pages through the remaining scatterlist entries. It prepares pages for GTT DMA and publishes them. Release finishes GTT preparation, frees only the real pages, frees the SG table, and clears dirty state.

## Dependencies
The file depends on i915 scatterlist iteration, GEM object allocation/init, GTT page preparation/finish, cache coherency selection, and Linux page allocation.

## Integration Points
Selftests include this helper to construct large logical GEM objects for boundary and page-table tests. The object uses normal GEM page lifecycle helpers, so it can pass through common code without needing a production backend.

## Risks
The scatterlist intentionally aliases a small set of pages across a larger object. This is only valid for selftests; production use would corrupt object semantics. Cleanup must free only the real allocated pages, using `obj->scratch` to stop before repeated aliases.

## Test/Build Signals
The file is under `selftests`, so build coverage depends on i915 selftest configuration. Runtime signals include successful creation of huge logical objects and GTT preparation without full memory allocation.
