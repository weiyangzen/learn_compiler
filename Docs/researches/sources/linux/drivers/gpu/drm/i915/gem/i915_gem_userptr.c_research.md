# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_userptr.c

## Purpose
This file implements GEM userptr objects, which wrap page-aligned userspace memory for GPU access. It validates user ranges, tracks MMU invalidations, pins user pages during submission, builds scatter-gather tables from those pages, and releases/dirty-marks them when GPU access ends.

## Important APIs/Data Structures
Key APIs are `i915_gem_userptr_ioctl()`, `i915_gem_object_userptr_submit_init()`, `i915_gem_object_userptr_submit_done()`, and `i915_gem_object_userptr_validate()`. Internal callbacks include `i915_gem_userptr_invalidate()`, `i915_gem_userptr_get_pages()`, `i915_gem_userptr_put_pages()`, and `i915_gem_userptr_release()`. Important state lives in `obj->userptr.ptr`, `notifier`, `notifier_seq`, `pvec`, and `page_ref`.

## Control Flow
The ioctl rejects unsupported hardware without LLC/snoop coherency, invalid flags, oversized or unaligned ranges, inaccessible pointers, unsynchronized mode, and read-only objects on VMs without read-only PTE support. Optional probe walks VMAs to reject holes and PFN/mixed mappings. With MMU notifier support, it allocates a proxy/no-mmap GEM object, sets CPU domains and LLC coherency, stores the user pointer, marks read-only if requested, inserts an interval notifier, creates a GEM handle, and drops the allocation reference.

Submission initialization reads the notifier sequence, locks/unbinds stale object state, pins all user pages with `pin_user_pages_fast()`, relocks the object, retries if invalidation raced, stores the page vector, and instantiates GEM pages through the object ops. Page get builds an SG table from the pinned page vector, prepares it for GTT DMA with segment fallback, and publishes pages. Page put releases shmem-like state, finishes GTT DMA, dirty/accesses pages when needed, frees the SG table, and drops the user-page reference.

## Dependencies
The file depends on MMU interval notifiers, GUP pinning, VMA iteration, i915 object/shmem release helpers, GTT page preparation, scatterlist creation, and GEM ioctl handle creation.

## Integration Points
Exec/submission code calls submit init/done to ensure user pages remain valid around GPU use. The object ops disable dma-buf export, pwrite, pread, and mmap-style CPU access because direct userspace pointer access is expected.

## Risks
User memory can change or disappear asynchronously; notifier sequence checks and unbind/retry are essential. Dirty marking uses `trylock_page()` to avoid deadlocks with migration invalidation, which can miss some dirty marks. Userptr is not a first-class sharing interface and rejects dma-buf export. Hardware coherency limitations make the ioctl unavailable on non-snooping platforms.

## Test/Build Signals
Build behavior changes when `CONFIG_MMU_NOTIFIER` is disabled, returning `-ENODEV`. Runtime signals include userptr ioctl validation, PROBE failures, MMU invalidation retries (`-EAGAIN`), GUP failures, read-only userptr behavior, and submission validation.
