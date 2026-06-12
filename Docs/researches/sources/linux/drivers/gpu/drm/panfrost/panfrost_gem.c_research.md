# Research: sources/linux/drivers/gpu/drm/panfrost/panfrost_gem.c

## Purpose
This file implements Panfrost GEM buffer-object management. It covers BO allocation, per-file GPU VA mappings, PRIME import/export, cache maintenance, labels, debugfs reporting, transparent hugepage setup, and object teardown.

## Important APIs/Data Structures
The file operates on `struct panfrost_gem_object` and `struct panfrost_gem_mapping`. It defines `panfrost_gem_funcs` for DRM GEM object operations and `panfrost_dma_buf_ops` for exported dma-bufs. Important APIs include `drm_gem_shmem_create()`, `drm_mm_insert_node_generic()`, `panfrost_mmu_map()`, `panfrost_mmu_unmap()`, `drm_gem_shmem_get_pages_sgt()`, `drm_gem_dmabuf_export()`, `drm_gem_shmem_prime_import_sg_table()`, `dma_sync_single_for_device()`, and `drm_gem_huge_mnt_create()`.

## Control Flow
Object creation initializes mapping and label locks, assigns GEM funcs, chooses default CPU mmap cache mode, and optionally registers debugfs tracking. `panfrost_gem_create()` validates flags, rounds heap BOs to 2 MiB, creates shmem storage, and records noexec/heap/WB mapping state. `panfrost_gem_open()` creates a mapping for the file's MMU, allocates GPU VA with special alignment/color rules, and maps non-heap BOs immediately. `close()` removes and releases that mapping. Free removes shrinker/debugfs links, checks mappings are gone, frees heap sg tables, labels, and shmem resources. PRIME and cache-sync helpers keep imported/exported buffers coherent.

## Dependencies
The file depends on DRM GEM shmem, DRM MM, dma-buf, DMA mapping, Panfrost device/driver/GEM/MMU headers, and optional debugfs/transparent-hugepage configuration.

## Integration Points
`panfrost_drv.c` uses GEM creation, import, label, sync, and mapping APIs for ioctls. `panfrost_job.c` holds mappings and increments `gpu_usecount` while jobs reference BOs. `panfrost_mmu.c` maps/unmaps mappings and handles heap fault backing. `panfrost_gem_shrinker.c` purges purgeable shmem objects through teardown helpers.

## Risks
Mapping refcounts span GEM handles, jobs, MMU contexts, and shrinker activity; imbalance risks leaks or use-after-free. Heap BOs are lazily fault-backed and cannot be CPU-mapped like regular BOs. Cache maintenance is only implemented for non-imported cached mappings and relies on DMA APIs. Executable BO VA placement must avoid problematic boundaries. The transparent hugepage variable is conditionally defined by config, so references must stay guarded.

## Test/Build Signals
Build signals include successful compilation with DRM shmem, dma-buf, and optional debugfs/THP variants. Runtime signals include BO create/open/close/free without mapping leaks, correct mmap rejection for heap BOs, PRIME self-import returning the same object, cache-sync ioctls validating ranges/types, label updates visible in debugfs, and no shrinker races during purgeable BO destruction.
