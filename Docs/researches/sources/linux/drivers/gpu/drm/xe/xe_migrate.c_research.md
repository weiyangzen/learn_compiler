# Research: sources/linux/drivers/gpu/drm/xe/xe_migrate.c

## Purpose
`xe_migrate.c` implements the Xe migration engine helper layer. It builds GPU jobs for buffer copies, clears, VRAM/SRAM transfers, page-table updates, CCS metadata handling, and direct GPU-mediated memory access for BOs. The file owns the private `struct xe_migrate` context attached to a tile and backs migration with a special migration VM and permanent kernel copy queue.

## Important APIs/Data Structures
The central data structure is private `struct xe_migrate`, which stores the default migration `xe_exec_queue`, tile pointer, `job_mutex`, page-table BO, VM offsets for batch and mapping areas, a last-operation `dma_fence`, a `drm_suballoc_manager` for page-table update slots, and device-specific minimum copy chunk size.

Important exported APIs include `xe_migrate_alloc()`, `xe_migrate_init()`, `xe_migrate_copy()`, `xe_migrate_resolve()`, `xe_migrate_clear()`, `xe_migrate_to_vram()`, `xe_migrate_from_vram()`, `xe_migrate_vram_copy_chunk()`, `xe_migrate_access_memory()`, `xe_migrate_update_pgtables()`, `xe_migrate_wait()`, and migrate job locking helpers. Internal helpers emit PTE updates, XY fast copy or memory-copy commands, CCS copy/clear commands, TLB invalidation batches, and SRAM/VRAM mapping batches.

## Control Flow
Initialization creates a migration VM with `XE_VM_FLAG_MIGRATION`, allocates and pins a page-table BO, prepares the fixed VM layout, initializes suballocation state, then creates a permanent kernel migration queue. On teardown, `xe_migrate_fini()` unpins and releases the page-table BO, VM, queue, fence, suballocator, and mutex.

Copy and clear operations split work into chunks that fit the migration VM's temporary page-table slots and preemption limits. For each chunk, the code computes PTE update sizes, emits a first batch that maps source/destination pages, appends `MI_BATCH_BUFFER_END`, then emits the copy or clear body after the TLB invalidation boundary. Jobs are armed under `job_mutex`, dependency fences are attached for the first chunk, and partial progress is waited on if an error occurs.

Page-table updates choose a CPU path first and fall back to GPU update batches when the CPU path returns `-ETIME`. VRAM/SRAM copy paths DMA-map system pages into `drm_pagemap_addr` arrays, optionally use large-page PDE mappings, submit a migration job, and wait or chain fences depending on the caller.

## Dependencies
This file depends heavily on Xe VM, BO, page-table, exec queue, scheduler job, batch buffer, TLB invalidation, GGTT, MOCS, SR-IOV CCS, SVM, validation, and VRAM helpers. It also uses DRM TTM resources, DMA fences, DRM pagemap addresses, DRM suballocation, and generated workaround data.

## Integration Points
TTM move and eviction paths use `xe_migrate_copy()`, `xe_migrate_clear()`, and resolve helpers to move or initialize BO contents. VM bind paths use `xe_migrate_update_pgtables()` with caller-provided `xe_migrate_pt_update_ops`. SVM and GPU page-fault handling can use VRAM/SRAM migration helpers. SR-IOV VF CCS paths integrate through `xe_migrate_ccs_rw_copy()` and `xe_migrate_ccs_rw_copy_clear()`.

## Risks
The migration VM layout is fixed and size-limited; mistakes in slot math, identity VRAM offsets, or chunk sizing can corrupt unrelated mappings. CCS metadata handling has different paths for flat CCS, system CCS pages, VRAM resolves, and SR-IOV, making format and platform assumptions risky. Error paths must wait for already submitted partial chunks before returning. Locking is split between `job_mutex` for the migrate queue and VM dma-resv locking for user queues, so callers must use the correct lock discipline.

## Test/Build Signals
The file includes `tests/xe_migrate.c` under `CONFIG_DRM_XE_KUNIT_TEST`, so KUnit coverage exists for migration internals. Build signals include many platform guards such as `IS_DGFX`, `GRAPHICS_VER`, `has_usm`, `has_mem_copy_instr`, and `CONFIG_PROVE_LOCKING`; compiling multiple platform configurations is important. Runtime validation is visible through `drm_dbg`, `XE_WARN_ON`, tile assertions, and fence wait behavior on failures.
