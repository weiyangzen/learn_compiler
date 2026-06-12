# Research: sources/linux/drivers/gpu/drm/panfrost/panfrost_gem_shrinker.c

## Purpose
This file implements the Panfrost GEM shrinker for reclaiming purgeable shmem-backed BO pages under memory pressure. It counts reclaimable pages, purges eligible BOs, and registers/unregisters the shrinker with the kernel.

## Important APIs/Data Structures
The shrinker operates on `pfdev->shrinker_list`, `pfdev->shrinker_lock`, and `struct drm_gem_shmem_object` entries whose `madv_list` links were managed by the MADVISE ioctl. Important APIs include `shrinker_alloc()`, `shrinker_register()`, `shrinker_free()`, `drm_gem_shmem_is_purgeable()`, `drm_gem_shmem_purge_locked()`, `dma_resv_trylock()`, and `panfrost_gem_teardown_mappings_locked()`.

## Control Flow
`panfrost_gem_shrinker_count()` tries to lock the shrinker list and sums pages for purgeable BOs. `panfrost_gem_shrinker_scan()` walks the list until the requested scan count is reached, purges eligible BOs, removes purged entries from the list, and logs reclaimed bytes. `panfrost_gem_purge()` refuses BOs in GPU use, tries mapping and reservation locks, tears down GPU mappings, purges shmem pages, and releases locks. Init allocates and registers the shrinker; cleanup frees it.

## Dependencies
The file depends on Linux list/shrinker infrastructure, DRM device and shmem GEM helpers, and Panfrost device/GEM/MMU headers.

## Integration Points
`panfrost_drv.c` initializes shrinker state at probe and registers the shrinker after DRM registration; remove calls cleanup. `panfrost_ioctl_madvise()` moves retained DONTNEED BOs onto `pfdev->shrinker_list`. GEM free removes BOs from this list before destruction.

## Risks
The shrinker uses trylocks to avoid deadlocks, so reclaim may skip otherwise reclaimable BOs. Purging must not happen while GPU jobs reference a BO, enforced by `gpu_usecount`. Mapping teardown during purge must stay coordinated with MMU and GEM mapping refcounts. The log says bytes but prints `freed << PAGE_SHIFT`; the counter itself is page count.

## Test/Build Signals
Build signals include successful compilation with shrinker and DRM shmem helpers. Runtime signals include MADVISE DONTNEED objects appearing in shrinker count, memory pressure reclaiming pages only when `gpu_usecount` is zero, no deadlocks under concurrent job submission and BO close, and cleanup removing the shrinker on driver removal.
