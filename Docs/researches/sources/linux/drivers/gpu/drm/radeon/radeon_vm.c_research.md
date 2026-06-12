# Research: sources/linux/drivers/gpu/drm/radeon/radeon_vm.c

## Purpose
- Implements Radeon GPU virtual memory management for Cayman and newer generations.
- Manages VMIDs, page directories, page tables, BO virtual address mappings, page-table updates, invalidation cleanup, and VM flush/fence tracking.
- Emits DMA IBs to clear and update page directories/page tables.

## Important APIs/Data Structures
- Manager lifecycle: `radeon_vm_manager_init()` and `radeon_vm_manager_fini()`.
- VM lifecycle: `radeon_vm_init()` and `radeon_vm_fini()`.
- VMID APIs: `radeon_vm_grab_id()`, `radeon_vm_flush()`, and `radeon_vm_fence()`.
- BO mapping APIs: `radeon_vm_bo_add()`, `radeon_vm_bo_find()`, `radeon_vm_bo_set_addr()`, `radeon_vm_bo_update()`, `radeon_vm_bo_rmv()`, and `radeon_vm_bo_invalidate()`.
- Cleanup APIs: `radeon_vm_clear_freed()` and `radeon_vm_clear_invalids()`.
- Key structures include `struct radeon_vm`, `struct radeon_vm_id`, `struct radeon_vm_pt`, and `struct radeon_bo_va`.

## Control Flow
- Manager init delegates hardware setup to `radeon_asic_vm_init()` once, and fini releases active VMID fences and calls ASIC teardown.
- VM init allocates a page table pointer array, creates a VRAM page directory BO, clears it using a DMA IB, and initializes mutexes, interval tree, and status lists.
- Address assignment validates bounds and interval-tree overlap, records old mappings on `freed`, inserts new mappings on `cleared`, extends `max_pde_used`, and lazily allocates/clears page-table BOs.
- Page-directory update scans used page tables, batches contiguous PDE writes, syncs against the page-directory reservation, schedules a DMA IB, and fences the PD.
- BO update computes hardware PTE flags, handles system/GTT/VRAM address bases, estimates IB size, syncs invalid clears against last VMID use, updates PTEs with write/copy/set operations, fragments large contiguous ranges, fences page tables, and records `last_pt_update`.
- VMID allocation reuses a valid current ID, chooses a free ID, or selects the earliest active fence while preferring the same ring, returning a fence to wait on if reuse is needed.

## Dependencies
- Depends on `radeon.h` for VM structs, BOs, fences, IBs, GART data, and ASIC VM callbacks.
- Depends on `radeon_trace.h` for VM tracepoints.
- Uses DRM/Radeon VM page flag ABI constants from `<drm/radeon_drm.h>`.
- Uses Linux interval trees, lists, spinlocks, mutexes, and DMA reservation/fence APIs through included Radeon headers.

## Integration Points
- Command submission uses `radeon_vm_get_bos()` to add page directory/table BOs to validation and uses VMID/flush/fence helpers around IB scheduling.
- TTM movement invalidates BO mappings, which later flow through invalidated/freed/cleared lists.
- VM page writes use ASIC-specific `radeon_asic_vm_copy_pages()`, `radeon_asic_vm_write_pages()`, `radeon_asic_vm_set_pages()`, `radeon_asic_vm_pad_ib()`, and ring VM flush callbacks.
- Tracepoints expose VMID allocation, BO update ranges, PTE writes, and flushes.

## Risks
- VM locking rules are strict: comments require global and local mutexes for several operations while status lists use a separate spinlock.
- Address range math is in GPU pages and PDE block sizes; off-by-one errors can corrupt neighboring mappings.
- Page table allocation drops and reacquires the VM mutex, so races are handled by rechecking `vm->page_tables[pt_idx].bo`.
- Security depends on overlap checks, max PFN checks, and clearing freed/invalid mappings before reuse.
- Fragment PTE optimization assumes physical contiguity and correct alignment; system pages bypass it because they are not necessarily contiguous.

## Test/Build Signals
- Build validates ASIC VM callback signatures, interval-tree usage, and VM constants.
- Runtime signals include successful VM command submission, traceable PTE updates, no "va above limit" or conflict errors, correct BO invalidation after moves, and stable GPU behavior under VMID reuse.
