# Research: sources/linux/drivers/gpu/drm/xe/xe_bo.c

## Purpose
`xe_bo.c` is the core Xe buffer-object implementation. It integrates DRM GEM, TTM memory management, Xe VM/GGTT binding, migration engines, CPU fault handling, purgeability/shrinking, pinned BO suspend/resume backup, dma-buf movement, PXP setup, and GEM create/mmap ioctls.

## Important APIs/Data Structures
- `xe_mem_type_to_name[]`, placement templates, and helpers build TTM placement from `XE_BO_FLAG_*`.
- `struct xe_ttm_tt` extends `ttm_tt` with a scatter-gather table pointer and purgeable accounting flag.
- `xe_ttm_funcs` is the TTM callback table for TT creation/population, eviction placement, moves, IO memory reserve/PFN, CPU access, release/delete/swap notification, and eviction value checks.
- Public creation APIs include `xe_bo_init_locked()`, `xe_bo_create_user()`, locked/novm/pin/map variants, and managed BO helpers.
- Public movement/lifetime APIs include `xe_bo_validate()`, `xe_bo_migrate()`, `xe_bo_evict()`, `xe_bo_pin()`, `xe_bo_pin_external()`, unpin helpers, vmap/vunmap, read, shrink, decompress, and deferred put.
- GEM ioctl entry points are `xe_gem_create_ioctl()`, `xe_gem_mmap_offset_ioctl()`, and `xe_bo_dumb_create()`.

## Control Flow
Placement construction converts BO flags into ordered TTM places for VRAM, TT/system, and stolen memory, adding contiguous/topdown/visible constraints where needed. BO creation initializes GEM/TTM state, optionally fixed placement, VM reservation sharing, GGTT insertion, bulk move, and kernel-fence waits. Moves run through `xe_bo_move()`, which handles purge-on-evict, dma-buf remapping, SG mapping, dummy moves, multi-hop system/VRAM transitions, GPU clear/copy via migrate engines, CCS attach/detach, runtime PM, and SG unmap on system placement.

CPU mmap faults first try a nonblocking fast path under runtime PM and reservation trylock; the slow path drops/reacquires mmap lock as needed, validates/populates/migrates, rejects imported or purgeable/purged BOs, and inserts TTM PTEs. Shrinker paths distinguish purgeable discard from writeback/move shrinking and update global/shrinker page accounting. Pinned suspend/resume paths create backup BOs, copy via GPU or CPU depending on object type/restore phase, and later restore or unmap DMA.

## Dependencies
This file depends on Linux dma-buf, TTM, DRM GEM/TTM helpers, runtime PM, tracepoints, Xe VM/GGTT/migrate/PAT/PXP/SRI-OV CCS/shrinker/client/tile/stolen-manager subsystems, and uAPI definitions from `xe_drm.h`.

## Integration Points
`xe_device.c` registers GEM and mmap callbacks that enter this file. VM bind/fault code relies on BO validation, rebind notifications, and GPUVA lists. `xe_bo_evict.c` calls pinned backup/restore helpers. Display scanout uses dumb BO creation and CPU-visible placement flags. SVM, PXP, dma-buf PRIME, debugfs, and shrinker subsystems all connect through BO state.

## Risks
This is a high-risk concurrency boundary: reservation locks, `drm_exec`, runtime PM, GPU fences, VM locks, and TTM callbacks interact heavily. Purgeability is terminal after PURGED and must invalidate mappings before freeing pages. Movement may be asynchronous, so callers must observe kernel fences before CPU/GPU access. Fixed placement and contiguous pinned VRAM restore have strict flag constraints. Imported dma-buf and device unplug paths have special placement/unmap behavior.

## Test/Build Signals
Build coverage is broad because most Xe subsystems include BO APIs. Runtime signals include GEM create/mmap, VM bind/page fault, migration between system/VRAM, dma-buf import/export, shrinker pressure, madvise purge, suspend/resume pinned restore, dumb buffer scanout, PXP property creation, decompression, and KUnit coverage included under `CONFIG_DRM_XE_KUNIT_TEST`.
