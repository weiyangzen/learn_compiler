# Research: sources/linux/drivers/gpu/drm/xe/xe_bo.h

## Purpose
`xe_bo.h` is the public buffer-object interface for the Xe DRM driver. It defines BO placement flags, page-size constants, memory placement IDs, purgeability states, and the API used by VM, GGTT, migration, suspend/resume, GEM ioctl, mmap, shrinker, and managed-kernel-buffer paths.

## Important APIs/Data Structures
- `XE_BO_FLAG_*` encodes user/kernel ownership, placement (`SYSTEM`, `VRAM0`, `VRAM1`, `STOLEN`), GGTT mapping, pinning, CPU access, fixed placement, page table use, compression requirements, restore behavior, and internal 64K alignment state.
- `enum xe_madv_purgeable_state` models `WILLNEED`, `DONTNEED`, and terminal `PURGED` states.
- Creation APIs include `xe_bo_init_locked()`, `xe_bo_create_locked()`, `xe_bo_create_user()`, pin/map helpers, and managed `devm`-style helpers.
- Lifetime APIs include `xe_bo_get()`, `xe_bo_get_unless_zero()`, `xe_bo_put()`, deferred put helpers, and async BO-device workqueue setup/fini.
- Placement/migration APIs include `xe_bo_placement_for_flags()`, `xe_bo_validate()`, `xe_bo_migrate()`, `xe_bo_evict()`, pinned-evict/restore helpers, and address helpers.
- Inline purgeability accounting helpers adjust `vma_count` and `willneed_count` while asserting the BO reservation lock is held.

## Control Flow
Callers create a BO through a create/init helper, then validate, pin, map, migrate, or export it through this interface. Most mutating operations require the BO reservation lock or a `drm_exec` transaction. Purgeability flows through locked inline helpers: active VMA/export users take WILLNEED references, releases can transition to DONTNEED, and PURGED is terminal.

## Dependencies
The header depends on TTM (`ttm_tt`, `ttm_bo`, placements), DRM GEM reservation semantics, Xe VM/GGTT/validation types, and Xe VRAM/tile types. It also exposes constants consumed by ioctl and mmap code.

## Integration Points
`xe_bo.c` implements the declared APIs. `xe_device.c` wires BO operations into DRM driver callbacks. `xe_bo_evict.c` uses pinned-BO helpers for suspend/remove. VM bind, page fault, migration, PXP, SVM, debugfs, and display scanout paths consume the flags and helpers.

## Risks
Flag combinations are dense and order-sensitive, especially contiguous VRAM flag bits and GGTT tile flags. Inline purgeability helpers require reservation locking; misuse can corrupt shrinker accounting. Deferred put helpers intentionally bypass immediate finalization in restricted contexts and require `xe_bo_put_commit()`.

## Test/Build Signals
Build coverage comes from all Xe objects including this header. KUnit references in `xe_bo.c` can exercise BO behavior. Compile failures around flag names, TTM types, or lock assertions would quickly surface API drift.
