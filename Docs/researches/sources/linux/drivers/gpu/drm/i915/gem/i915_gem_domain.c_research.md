# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_domain.c

## Purpose

This file manages i915 GEM cache-domain transitions and user-facing cache-domain ioctls. It coordinates when object contents are visible through CPU cached access, write-combined access, GTT mappings, GPU render writes, and display scanout. It also prepares display-plane pinning by selecting a display-safe cache level and flushing scanout buffers.

## Important APIs and Data Structures

Key exported functions are `i915_gem_object_set_cache_level()`, `i915_gem_object_set_to_wc_domain()`, `i915_gem_object_set_to_gtt_domain()`, `i915_gem_object_set_to_cpu_domain()`, `i915_gem_set_domain_ioctl()`, `i915_gem_get_caching_ioctl()`, `i915_gem_set_caching_ioctl()`, `i915_gem_object_pin_to_display_plane()`, `i915_gem_object_prepare_read()`, and `i915_gem_object_prepare_write()`.

The central data structure is `struct drm_i915_gem_object`, especially `read_domains`, `write_domain`, `cache_coherent`, `cache_dirty`, `mm.dirty`, `pat_set_by_user`, `vma.list`, and frontbuffer state. Domain constants such as `I915_GEM_DOMAIN_CPU`, `I915_GEM_DOMAIN_GTT`, `I915_GEM_DOMAIN_WC`, and `I915_GEM_DOMAIN_RENDER` drive the state machine.

## Control Flow

`flush_write_domain()` is the core transition helper. It checks the current `write_domain`, flushes or barriers the relevant path, notifies frontbuffer users for GTT writes, marks render writes cache-dirty when needed, and clears the write domain.

The set-domain helpers first wait for GPU activity, pin pages to stabilize backing storage, flush any conflicting write domain, apply a memory barrier when first entering direct WC or GTT access, then update `read_domains`, `write_domain`, and dirty state. CPU-domain setup additionally clflushes if the CPU read domain was invalid and calls `__start_cpu_write()` for CPU writes.

`i915_gem_set_domain_ioctl()` validates user domain requests, handles userptr validation as a special case, rejects proxy objects, locks and pins the object, dispatches to WC/GTT/CPU setup, then invalidates frontbuffer state for writes. Caching ioctls translate legacy user caching modes to `enum i915_cache_level` and reject dgfx, user PAT-managed objects, and unsupported proxy cases. Display pinning first forces WT or uncached coherency, pins a GGTT VMA with mappable preference, marks scanout, and flushes if necessary.

## Dependencies

The file depends on object locking and pinning from `i915_gem_object.h`, clflush helpers, GGTT/VMA helpers, frontbuffer helpers, LMEM checks, wait/fence state, and platform feature predicates from `i915_drv.h`. It also calls into ioctl declarations in `i915_gem_ioctls.h`.

## Integration Points

This file is used by mmap and pread/pwrite paths through prepare-read/write helpers, by execbuffer relocation and GPU submission through cache flushing and domain state, by display code through `i915_gem_object_pin_to_display_plane()`, and by userspace ABI through caching and set-domain ioctls.

## Risks

Incorrect domain transitions can produce stale scanout, stale CPU reads, GPU reads of dirty CPU cachelines, or unnecessary full-object clflush overhead. PAT-user-managed objects intentionally bypass some kernel cache assumptions, so callers must not rely on `cache_coherent` or `cache_dirty` as authoritative for those objects. Locking and page pinning are required before touching backing-store-dependent state.

## Test and Build Signals

Build coverage should catch missing prototypes through `i915_gem_domain.h` and ioctl declarations. Runtime signals include GEM coherency selftests, set-domain/caching ioctl tests, mmap/pread/pwrite coherency tests, display scanout/pageflip tests, and dgfx/PAT negative tests expecting `-ENODEV` or `-EOPNOTSUPP`.
