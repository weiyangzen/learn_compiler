# Research: sources/linux/drivers/gpu/drm/xe/xe_migrate.h

## Purpose
`xe_migrate.h` declares the public migration-layer contract for Xe internals. It exposes allocation, initialization, memory copy/clear, VRAM/SRAM transfer, page-table update, CCS copy, memory access, wait, and locking APIs while keeping the actual `struct xe_migrate` opaque.

## Important APIs/Data Structures
`enum xe_migrate_copy_dir` selects copy direction between VRAM and SRAM. `struct xe_migrate_pt_update_ops` provides `populate`, `clear`, and optional `pre_commit` callbacks used by page-table code to write PTE data into command buffers or mapped page tables. `struct xe_migrate_pt_update` carries callback state plus VMA operations, GPU job pointers, TLB invalidation jobs for primary/media GTs, and tile ID.

The header declares `xe_migrate_to_vram()`, `xe_migrate_from_vram()`, `xe_migrate_copy()`, `xe_migrate_resolve()`, `xe_migrate_clear()`, `xe_migrate_update_pgtables()`, `xe_migrate_access_memory()`, and helpers to fetch the migration queue, LRC, or VM.

## Control Flow
Consumers allocate a context with `xe_migrate_alloc()` and initialize it with `xe_migrate_init()`. Copy and clear callers pass BO/resource objects and receive a completion `dma_fence`. VM update callers construct `xe_migrate_pt_update` with callbacks and submit it through `xe_migrate_update_pgtables()`. Lock helpers allow shared code to handle migration queues and user queues with different lock expectations.

## Dependencies
The header forward-declares most dependencies to minimize include impact. It directly includes only `<linux/types.h>` and relies on external definitions of `dma_fence`, `drm_pagemap_addr`, `ttm_resource`, Xe BOs, VMs, VMAs, sync entries, TLB jobs, tiles, and exec queues.

## Integration Points
The page-table subsystem integrates through `xe_migrate_pt_update_ops`. BO move/clear paths integrate through copy, resolve, and clear functions. Fault/SVM or debug access paths can call VRAM transfer and memory access helpers. SR-IOV CCS code uses the declared CCS read/write helpers.

## Risks
The callback interface lets callers write PTE data into either an `iosys_map` or raw command-buffer position; mismatched assumptions about offsets and qword counts can corrupt page tables. Fence ownership is returned to callers and must be handled correctly. `xe_migrate_job_lock_assert()` compiles to a no-op without `CONFIG_PROVE_LOCKING`, so lock bugs may only be caught in proving builds.

## Test/Build Signals
The header exposes KUnit-visible functions such as `xe_migrate_update_pgtables()` and lock assertions. Build coverage should include `CONFIG_PROVE_LOCKING`, `CONFIG_DRM_XE_KUNIT_TEST`, SR-IOV configurations, and platforms with and without USM or flat CCS.
