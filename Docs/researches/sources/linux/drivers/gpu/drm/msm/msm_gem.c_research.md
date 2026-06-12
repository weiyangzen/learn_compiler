# Research: sources/linux/drivers/gpu/drm/msm/msm_gem.c

## Purpose
Implements msm GEM buffer object lifecycle, page backing, cache synchronization, LRU residency tracking, CPU mmap/vmap access, IOVA allocation and pinning, madvise/purge/evict behavior, debug descriptions, handle creation, import, and kernel BO helpers.

## Important APIs and Data Structures
This file operates on `struct msm_gem_object` from `msm_gem.h` and DRM GEM objects. Public APIs include page helpers (`msm_gem_get_pages_locked()`, `msm_gem_pin_pages_locked()`), VMA/IOVA helpers (`msm_gem_get_iova()`, `msm_gem_set_iova()`, `msm_gem_get_and_pin_iova*()`, `msm_gem_unpin_iova()`), CPU helpers (`msm_gem_get_vaddr*()`, `msm_gem_put_vaddr*()`, `msm_gem_cpu_prep()`, `msm_gem_cpu_fini()`), residency helpers (`msm_gem_madvise()`, `msm_gem_purge()`, `msm_gem_evict()`, `msm_gem_active()`), allocation/import helpers (`msm_gem_new_handle()`, `msm_gem_new()`, `msm_gem_import()`, `msm_gem_kernel_new()`, `msm_gem_kernel_put()`), and debug helpers.

## Control Flow
Object creation validates cache flags, allocates an msm object, initializes DRM GEM memory, places it on the unbacked LRU, adds it to the global object list, and creates a mmap offset. Pages are allocated lazily by `get_pages()`, converted to an sg_table, synced for non-cached device use, accounted in global memory, and moved to active LRUs. IOVA access locks the VM and object with `drm_exec`, finds or creates a `drm_gpuva`, maps pages into the MMU on pin, and unmaps/closes VMAs on unpin/close/free. CPU mmap faults allocate pages and insert PFNs; vmap pins pages and maintains `vmap_count`. Madvise moves objects between WILLNEED/DONTNEED/purged states. Purge and evict remove IOMMU mappings, CPU mappings, mmap offsets, and backing pages as appropriate. Free removes the object from global lists, tears down remaining VMAs, handles imported vs local backing, releases shared reservation objects, and frees metadata.

## Dependencies
Depends on DRM GEM, drm_gpuvm, drm_exec, DRM PRIME page/sg helpers, shmem backing files, dma_resv synchronization, Linux vmap/vunmap, DMA mapping APIs, GPU memory tracepoints, msm MMU/VMA helpers from other GEM VM files, KMS VM state, and GEM LRU/shrinker infrastructure initialized in `msm_drv.c`.

## Integration Points
The main driver ioctls call allocation, info, CPU prep/fini, and madvise helpers. Framebuffer and fbdev code pin BOs into the KMS VM and map kernel vaddrs. PRIME code calls pin/vmap/export hooks. GPU submit paths pin active BOs, attach fences to reservations, and call active unpin on retire. Debugfs uses describe helpers and shrinker paths call purge/evict/vunmap.

## Risks
Locking is complex: object reservation locks, VM reservation locks, LRU lock, and global object lock have documented order requirements. Lazy VMA retention uses `vma_ref`; incorrect get/put can leak or prematurely close KMS VM mappings. Imported objects own sg_table/page arrays differently from native objects. `MSM_BO_NO_SHARE` changes reservation object ownership and is rejected for KMS/PRIME sharing. Purge/evict paths must avoid pinned, vmapped, or imported buffers. Cache maintenance is marked TODO for CPU prep/fini, while WC sync is handled on page allocation/free.

## Test and Build Signals
Runtime tests should cover GEM allocation, mmap faults, CPU prep/fini waits and no-sync behavior, vmap/vunmap nesting, IOVA get/set/pin/unpin, KMS framebuffer pinning, PRIME import/export, madvise purge/retained results, shrinker-driven purge/evict, imported dma-buf lifetime, VM_BIND coexistence, and debugfs GEM summaries. Build requires DRM GPUVA/GEM APIs and msm MMU/VMA helpers.
