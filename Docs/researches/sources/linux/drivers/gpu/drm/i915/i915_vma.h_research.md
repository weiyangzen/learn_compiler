# Research: sources/linux/drivers/gpu/drm/i915/i915_vma.h

## Purpose
This header exposes the VMA API used by i915 GEM, GT, GGTT, display, eviction, and resource-management code. It provides inline state queries and refcount/pin helpers around `struct i915_vma`, plus declarations for the heavier lifecycle functions implemented in `i915_vma.c`.

## Important APIs/Data Structures
- State helpers: `i915_vma_is_active()`, `i915_vma_is_ggtt()`, `i915_vma_is_dpt()`, `i915_vma_is_bound()`, `i915_vma_is_closed()`.
- Address helpers: `i915_vma_size()`, `i915_vma_offset()`, `i915_ggtt_offset()`, `i915_ggtt_pin_bias()`.
- Lifetime helpers: `i915_vma_get()`, `i915_vma_tryget()`, `i915_vma_put()`, `i915_vma_wait_for_bind()`, `i915_vma_sync()`.
- Pin and fence helpers: `i915_vma_pin_ww()`, `i915_vma_pin()`, `i915_ggtt_pin()`, `i915_vma_unpin()`, `i915_vma_pin_fence()`, `i915_vma_unpin_fence()`.
- Mapping helpers: `i915_vma_get_iomap()`, `i915_vma_pin_iomap()`, `i915_vma_unpin_iomap()`.
- Teardown and shrinker helpers: `i915_vma_unbind()`, `i915_vma_unbind_async()`, `i915_vma_destroy()`, `i915_vma_make_shrinkable()`.

## Control Flow
The header's inlines enforce the expected VMA flow: callers query state, take references, pin or bind VMAs, use offsets or iomaps only after bind completion, then unpin and eventually unbind or destroy. `i915_vma_sync()` centralizes waiting for pending bind work before operations that require completed PTE programming.

## Dependencies
- `i915_active`, `i915_gem_ww`, `i915_vma_types`, and `i915_vma_resource` define the referenced VMA state.
- GEM object helpers provide object lifetime and map/unmap behavior.
- DRM mm nodes define allocation and address state.
- DMA fences represent async bind/unbind completion.

## Integration Points
- Public VMA declarations are consumed by GEM object code, execbuf, eviction, display scanout setup, and GVT exports.
- Inline bind-state and pin-state helpers encode the flags layout from `i915_vma_types.h`.
- `i915_vma_resource_init_from_vma()` bridges live VMA state to async resource snapshots.
- The display VMA interface uses the exported VMA functions to pin and identify display mappings.

## Risks
- Many helpers assume callers already hold the correct object or VM lock; misuse can look type-safe while still racing state changes.
- Inline flag operations must match the exact bit assignments in `struct i915_vma`.
- Address helpers differ between raw node offsets and guard-adjusted offsets, so callers must choose the right helper for hardware programming versus allocator accounting.

## Test/Build Signals
- Inline `GEM_BUG_ON` checks validate GGTT-only and bind-complete assumptions in debug builds.
- `BUILD_BUG_ON` use in implementation ties constants such as `PIN_GLOBAL` and `I915_VMA_GLOBAL_BIND`.
- Compile coverage of this header is broad because it is included by most VMA consumers.
