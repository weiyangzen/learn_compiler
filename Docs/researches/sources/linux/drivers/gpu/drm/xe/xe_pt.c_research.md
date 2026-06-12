# Research: sources/linux/drivers/gpu/drm/xe/xe_pt.c

## Purpose
`xe_pt.c` implements Xe GPU page-table allocation, population, bind/unbind staging, PTE zapping, page-reclaim-list generation, migration-backed page-table updates, TLB invalidation scheduling, and commit/abort/fini handling for VM operations.

## Important APIs/Data Structures
- `struct xe_pt_dir` extends `struct xe_pt` with child and staging arrays.
- `xe_pt_create()`, `xe_pt_populate_empty()`, `xe_pt_destroy()`, `xe_pt_clear()`, and `xe_pt_shift()` manage page-table objects.
- `xe_pt_update_ops_prepare()`, `xe_pt_update_ops_run()`, `xe_pt_update_ops_fini()`, and `xe_pt_update_ops_abort()` form the public update pipeline.
- `xe_pt_zap_ptes()` and `xe_pt_zap_ptes_range()` clear PTEs for VMA or SVM invalidation paths.
- Walk-state structs such as `xe_pt_stage_bind_walk` and `xe_pt_stage_unbind_walk` drive bind/unbind tree walks.
- `struct xe_vm_pgtable_update` and `struct xe_vm_pgtable_update_op` hold staged page-table writes and child replacement state.

## Control Flow
Creation allocates metadata and a pinned 4 KiB pagetable BO, with directory nodes carrying child/staging arrays. Bind preparation walks the virtual range, chooses leaf vs lower-level descent, allocates missing page tables, encodes PTE/PDE values, handles compact/64K/huge PTE decisions, tracks shared-table updates, and prepares CPU-side staging state. Unbind preparation walks shared page tables, stages removal of non-shared entries, optionally generates page reclaim entries, marks TLB invalidation needs, and updates staging. Run creates optional TLB invalidation jobs, calls `xe_migrate_update_pgtables()` to update GPU-visible page tables, commits CPU-side child pointers, inserts range fences, pushes invalidation jobs, installs dma-resv fences, updates VMA/SVM range tile state, and returns the migration fence. Abort unwinds prepared staging, and fini frees staged allocations and deferred BO puts.

## Dependencies
This file depends on GTT bit definitions, BO/TTM resource cursors, DRM GPUVA ops, exec queues, migration, sched jobs, sync entries, SVM/userptr, TLB invalidation jobs, page reclaim, range fences, VM locking, stolen/VRAM resources, PAT/PTE ops through `vm->pt_ops`, and trace/debug helpers.

## Integration Points
- VM bind, unbind, remap, prefetch, and SVM driver ops all flow through the update-ops pipeline.
- Migration engines perform actual GPU writes to page tables.
- TLB invalidation jobs synchronize primary/media GTs after updates.
- BO dma-resv fences and VM range fences serialize page-table updates with execution and memory movement.
- Userptr/SVM notifier locks protect CPU page mappings and retry invalidations.

## Risks
- Locking is complex: VM lock, BO dma-resv, SVM notifier locks, and range fences must align with prepare/run/abort/fini phases.
- Staging and commit are split between CPU metadata and GPU-visible page-table writes; failures after the point of no return can kill the VM.
- 64K, compact, huge PTE, purged BO, null VMA, scratch-page, and device-atomic cases all change PTE encoding.
- Page reclaim list generation can fall back to full invalidation if it sees unsupported levels, skipped PTEs, zero PTEs, or overflow.
- Tile/media GT handling changes fence reservation and invalidation behavior.

## Test/Build Signals
- `ALLOW_ERROR_INJECTION()` covers page-table creation, prepare, and run error paths.
- Build coverage validates many cross-subsystem contracts.
- VM bind/unbind/remap/prefetch tests, userptr invalidation, SVM range mapping, purged BO rebinding, multi-tile operation, TLB invalidation, page reclaim, and GPU fault-mode tests are the main runtime signals.
