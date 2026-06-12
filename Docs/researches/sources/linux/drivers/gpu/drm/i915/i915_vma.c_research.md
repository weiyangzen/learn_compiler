# Research: sources/linux/drivers/gpu/drm/i915/i915_vma.c

## Purpose
This file implements i915 virtual memory area lifecycle management: creating VMAs for GEM objects, binding them into GGTT or per-process address spaces, pinning and unpinning them for GPU/display use, mapping GGTT-backed memory to CPU-visible I/O addresses, and evicting or unbinding VMAs synchronously or asynchronously.

## Important APIs/Data Structures
- Allocation and creation: `i915_vma_alloc()`, `i915_vma_free()`, `vma_create()`, lookup/create helpers for object VMAs.
- Binding and async work: `struct i915_vma_work`, `i915_vma_work()`, `i915_vma_bind()`, `i915_vma_wait_for_bind()`.
- Pinning: `i915_vma_pin_ww()`, `i915_vma_pin()`, `i915_ggtt_pin()`, `try_qad_pin()`.
- CPU/GGTT mapping helpers: `i915_vma_pin_iomap()`, `i915_vma_unpin_iomap()`, `i915_vma_flush_writes()`.
- Placement and page helpers: `i915_vma_misplaced()`, `i915_gem_valid_gtt_space()`, `i915_vma_get_pages()`, `vma_invalidate_tlb()`.
- Teardown: `i915_vma_close()`, `i915_vma_destroy()`, `__i915_vma_evict()`, `i915_vma_unbind()`, `i915_vma_unbind_async()`.
- Module slab hooks: `i915_vma_module_init()` and `i915_vma_module_exit()`.

## Control Flow
Creation allocates a zeroed VMA, derives size from the object or GGTT view, inserts it into the VM unbound list, and records it in either the object GGTT list or object rbtree. Pinning first attempts a fast existing-pin path, gets pages, obtains a runtime-PM wakeref, optionally prepares async bind work and page-table stash, locks the VM, inserts into the address allocator if needed, binds missing global/local mappings, marks pages active, and increments the pin count. Unbind validates that the VMA is not pinned, waits for activity, flushes GGTT writes and fences, publishes a `i915_vma_resource` unbind fence, clears bind/error/write flags, detaches the VMA from VM lists, removes the drm-mm node, and drops page references when allowed.

## Dependencies
- GEM object locking, page backing, shrinker, tiling, frontbuffer, and lmem helpers.
- GT runtime PM, engine barriers, TLB invalidation, requests, and heartbeat state.
- `i915_vma_resource` for snapshotted async unbind state and bind dependency tracking.
- DRM mm nodes, dma fences, dma-fence-work, scatter-gather tables, and Linux slab allocation.
- Display parent interface for the exported `i915_display_vma_interface`.

## Integration Points
- GEM execbuffer and display pinning call into VMA pin/bind paths to obtain stable GPU-visible addresses.
- GGTT display paths use map-and-fenceable state, fence registers, scanout flags, and `i915_ggtt_clear_scanout()`.
- Async bind/unbind integrates with object reservation fences and `i915_sw_fence_work`.
- VM eviction and shrinker paths depend on unpinned VMAs being safely detachable while respecting object locks.
- Module init creates the `i915_vma` slab cache used by all VMA allocations.

## Risks
- Lock ordering spans object reservation locks, `vm->mutex`, active references, runtime-PM wakerefs, and async fence signaling; mistakes can deadlock or race teardown.
- Pin-count bits share the atomic flags word with bind and state flags, so overflow and bitmask assumptions must stay synchronized with `i915_vma_types.h`.
- Async bind/unbind depends on preserved page sg tables and correct range dependency tracking; dropping pages too early can corrupt PTE programming or object lifetime.
- GGTT write flushing and fence revocation order is critical before unbinding map-and-fenceable regions.

## Test/Build Signals
- Heavy use of `GEM_BUG_ON`, `GEM_WARN_ON`, lockdep assertions, and debug allocator stack printing catches invariant violations.
- Selftests are included through `selftests/i915_vma.c` when `CONFIG_DRM_I915_SELFTEST` is enabled.
- Module init failure returns `-ENOMEM` if the VMA slab cache cannot be created.
