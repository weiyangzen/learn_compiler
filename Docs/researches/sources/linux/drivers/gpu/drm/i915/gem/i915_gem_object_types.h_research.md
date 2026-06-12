# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_object_types.h

## Purpose

This header defines the core i915 GEM object data model: backend operations, cache levels, mmap/map types, mmap-offset records, page iterators, LUT handles, and the full `struct drm_i915_gem_object`.

## Important APIs and Data Structures

`struct drm_i915_gem_object_ops` defines backend behavior for page acquisition/release, truncate, shrink, pread/pwrite, mmap offset, virtual unmap, dmabuf export, LRU adjustment, delayed free, migration, release, and mmap ops. Operation flags describe shrinkability, proxy objects, self-managed shrink lists, and no-mmap objects.

`enum i915_cache_level` models GTT caching policy: none, LLC, L3+LLC, WT, and max sentinel. `enum i915_map_type` and `enum i915_mmap_type` define kernel and userspace mapping modes. `struct i915_mmap_offset` stores fake-offset nodes. `struct i915_gem_object_page_iter` caches scatterlist lookups.

`struct drm_i915_gem_object` embeds DRM GEM/TTM storage, ops, VMA list/tree, context lookup handles, ww lock list link, mmap offset tree, flags, placement and memory-region state, PAT/coherency fields, frontbuffer pointer, tiling, page backing, TTM auxiliary state, PXP key metadata, and backend-specific union storage.

## Control Flow

This header has no executable control flow, but it defines the state transitions other files implement. The comments describe when fields are stable, such as memory flags only under lock or pin, and unknown-state reads only after moving fences signal.

## Dependencies

It includes Linux MMU notifier support, DRM GEM, TTM buffer object definitions, i915 UAPI constants, active/selftest/VMA resource headers, and GT defines.

## Integration Points

Every object backend and user of GEM object internals relies on this definition. Files in this group use it for cache-domain transitions, execbuffer VMA lookup, mmap offset management, LMEM residency, frontbuffer tracking, migration, and object lifetime.

## Risks

Many fields have strict locking or lifetime rules. `pat_set_by_user` changes how cache helpers should interpret coherency state. `cache_dirty` has security implications for zeroed userspace pages and LLC-bypass-capable platforms. `userfault_count` and mmap offsets must match VM revocation state. The object union with TTM requires layout assumptions preserved by build checks elsewhere.

## Test and Build Signals

Build coverage validates structure layout assumptions and all field users. Runtime signals include object selftests, coherency tests, migration tests, mmap tests, TTM backend tests, frontbuffer/display tests, and shrinker/purge tests.
