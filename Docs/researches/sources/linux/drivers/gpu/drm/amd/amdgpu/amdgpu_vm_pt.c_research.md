# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_vm_pt.c

## Purpose
`amdgpu_vm_pt.c` implements page table hierarchy management for AMDGPU GPUVM. It walks PD/PT trees, allocates and clears table BOs, updates PDEs and PTEs, chooses huge-page/fragment encodings, frees unused tables after TLB flushes, and maps all tables for CPU update mode.

## Important APIs/Data Structures
- `struct amdgpu_vm_pt_cursor` stores tree walk state: PFN, parent, current entry, and level.
- Internal cursor helpers implement descendant/sibling/ancestor/DFS traversal.
- Public functions include `amdgpu_vm_pt_clear`, `amdgpu_vm_pt_create`, `amdgpu_vm_pt_free_root`, `amdgpu_vm_pde_update`, `amdgpu_vm_ptes_update`, `amdgpu_vm_pt_free_list`, and `amdgpu_vm_pt_map_tables`.
- Fragment and flag helpers include `amdgpu_vm_pte_fragment`, `amdgpu_vm_pte_update_flags`, and no-retry flag conversion.

## Control Flow
Page-table creation computes table size from VM manager level/block sizing, chooses VRAM or GTT, adds contiguous and CPU-access flags as needed, shares the root reservation object for child tables, and creates an `amdgpu_bo_vm` with room for child entries when not a leaf. Clearing validates the BO, maps it through the selected update backend, prepares an update job, writes all entries to a hardware-appropriate invalid/default value, and commits.

PTE updates start a cursor at the requested range and allocate missing tables unless the update is unlocked. The walker chooses whether the current level can represent the range, descends for smaller fragments, ascends for larger fragments, computes entry offsets and counts, emits backend updates with ASIC-adjusted flags, and frees child tables when huge-page or unmap operations cover them. Freed page-table BOs are moved to `tlb_flush_waitlist` and released after the TLB flush.

## Dependencies
The file depends on VM manager sizing from `amdgpu_vm.h`, AMDGPU BO creation/validation, TTM operation context, DRM device enter/exit, GMC PDE/PTE encoding helpers, VM update backends, and tracepoints.

## Integration Points
It is called by VM initialization, VM range updates, PDE refresh after page table moves, CPU update conversion, and VM teardown. It bridges the generic VA range operations in `amdgpu_vm.c` with backend-specific CPU or SDMA table writes.

## Risks
The cursor arithmetic is central and sensitive to root level, block size, and fragment size. Off-by-one mistakes can update the wrong PDE/PTE or free live child tables. Huge-page behavior differs before and after Vega10, and GFX12 flag variants alter PRT/PDE handling. Unlocked invalidation is restricted to leaves and warns if page-table free lists are used in that mode. NUMA MTYPE override only applies to contiguous system ranges and must not run on scattered `pages_addr` mappings.

## Test/Build Signals
Runtime signals include VM root clear success, allocation of child PTs on first map, correct huge-page/fragment mapping on supported ASICs, no stale child tables after unmap, successful CPU mapping of all tables when switching update mode, and tracepoint coverage for `amdgpu_vm_update_ptes`. Build signals include correct use of `struct_size`, DRM/TTM helpers, and GFX12 flag macros.
