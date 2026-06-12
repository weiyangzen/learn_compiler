# Research: sources/linux/drivers/gpu/drm/msm/msm_gem_shrinker.c

## Purpose
This file implements memory reclaim for MSM GEM objects. It registers shrinker callbacks for purgeable buffers, evictable buffers, and kernel virtual mappings so the driver can respond to system memory pressure without blindly tearing down active GPU resources.

## Important APIs/Data Structures
The main callbacks are `msm_gem_shrinker_count()`, `msm_gem_shrinker_scan()`, `msm_gem_shrinker_init()`, `msm_gem_shrinker_cleanup()`, and `msm_gem_shrinker_vmap()`. Reclaim is organized around `msm_drm_private::lru`, specifically the `dontneed`, `willneed`, and `vmap` LRUs. The `enable_eviction` module parameter controls whether buffers can be swapped/evicted, and `with_vm_locks()` coordinates reservation locking for all GPUVMs that reference a GEM object.

## Control Flow
The shrinker count path reports pages from the `dontneed` LRU plus `willneed` pages when swap is available. The scan path runs progressively more aggressive stages: purge inactive `dontneed`, evict inactive `willneed`, wait briefly for active purgeable objects when blocking reclaim is allowed, then wait and evict active swappable objects. Vmap reclaim scans at most `vmap_shrink_limit` entries and calls `msm_gem_vunmap()` for objects that can drop CPU mappings.

## Dependencies
It depends on Linux shrinker, reclaim, vmalloc, swap, DMA reservation, DRM GEM LRU, DRM GPUVM BO iteration, and MSM GEM helpers such as `msm_gem_purge()`, `msm_gem_evict()`, `msm_gem_active()`, and `msm_gem_vunmap()`.

## Integration Points
It is wired into `msm_drm_private` and emits `trace_msm_gem_shrink()` and `trace_msm_gem_purge_vmaps()`. Debugfs can invoke `msm_gem_shrinker_shrink()` directly. GPUVM integration matters because object reclaim must also lock VM reservations before changing mappings.

## Risks
The lock choreography in `with_vm_locks()` is sensitive: it skips shared reservations but gives up on contention rather than slow-locking, so reclaim can be opportunistic. Active reclaim waits only 10 ticks for bookkeeping fences, which limits stalls but may leave memory unreclaimed. Eviction depends on swap availability and `enable_eviction`.

## Test/Build Signals
Build coverage needs `CONFIG_DRM_MSM` plus shrinker and DRM GPUVM APIs. Runtime signals are shrinker trace events, debugfs shrink behavior under `CONFIG_DEBUG_FS`, and absence of reservation-lock warnings during memory pressure.
