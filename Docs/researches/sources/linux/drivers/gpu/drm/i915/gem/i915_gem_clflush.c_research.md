# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_clflush.c

## Purpose
`i915_gem_clflush.c` handles CPU cacheline flushing for GEM objects when explicit coherency maintenance is required. It can perform flushes synchronously or schedule them as reservation-fence-backed work.

## Important APIs/Data Structures
- Entry point: `i915_gem_clflush_object(struct drm_i915_gem_object *obj, unsigned int flags)`.
- Internal `struct clflush` embeds `struct dma_fence_work` and holds the target object.
- `clflush_ops` supplies work and release callbacks.
- Flags come from `i915_gem_clflush.h`: `I915_CLFLUSH_FORCE` and `I915_CLFLUSH_SYNC`.

## Control Flow
The public function requires the object lock, skips discrete GPUs, skips objects without struct pages, and skips naturally coherent objects unless forced. If asynchronous flushing is allowed and a reservation fence slot can be reserved, it creates `clflush` work, awaits existing reservation fences, adds a kernel fence, commits the work, and clears `cache_dirty`. If asynchronous setup fails but pages are already present, it flushes immediately. If pages are absent, it asserts the object is still in the CPU write domain and leaves flushing to acquisition.

## Dependencies
- Uses DRM cache helpers (`drm_clflush_sg()`), i915 object page pinning, reservation fences, `i915_sw_fence_work`, and frontbuffer flush notification.
- Includes tracing via `trace_i915_gem_object_clflush()`.

## Integration Points
- Called by GEM domain transitions and object coherency paths when CPU-written data must become visible to GPU/display access.
- Adds kernel reservation fences so later users wait for asynchronous flush completion.
- Notifies frontbuffer tracking with `ORIGIN_CPU` after the flush.

## Risks
- The function assumes callers hold the object lock; misuse can race page/cache state.
- On DGFX, dirty cache state is unexpected and only warned because the path returns without flushing.
- Asynchronous flush uses an object-reference cycle until work release; release must unpin pages and drop the object reference.
- Objects without `struct page` backing are treated as coherent, which relies on backend memory semantics.

## Test/Build Signals
- Build coverage comes from GEM domain/object code.
- Runtime signals include clflush tracepoints, frontbuffer invalidation behavior, coherency selftests, and absence of stale CPU data after GPU reads.
- Useful tests are GEM coherency and mmap/domain transition tests on LLC and non-LLC platforms.
