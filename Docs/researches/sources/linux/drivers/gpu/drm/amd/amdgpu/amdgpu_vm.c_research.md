# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_vm.c

## Purpose
`amdgpu_vm.c` is the main AMDGPU GPUVM implementation. It manages per-process GPU virtual address spaces, BO-to-VA mappings, page table update orchestration, VMID/PASID integration, fault handling, TLB flush sequencing, PRT lifetime, memory statistics, debug output, and VM manager initialization.

## Important APIs/Data Structures
- The interval tree `amdgpu_vm_it` indexes `struct amdgpu_bo_va_mapping` ranges by GPU page number.
- VM BO state helpers move `struct amdgpu_vm_bo_base` entries among `evicted`, `relocated`, `moved`, `idle`, `evicted_user`, `invalidated`, and `done`.
- Public mapping/update APIs include `amdgpu_vm_bo_add`, `amdgpu_vm_bo_map`, `amdgpu_vm_bo_replace_map`, `amdgpu_vm_bo_unmap`, `amdgpu_vm_bo_clear_mappings`, `amdgpu_vm_bo_update`, `amdgpu_vm_update_range`, `amdgpu_vm_update_pdes`, `amdgpu_vm_clear_freed`, and `amdgpu_vm_handle_moved`.
- Lifecycle APIs include `amdgpu_vm_init`, `amdgpu_vm_make_compute`, `amdgpu_vm_fini`, `amdgpu_vm_manager_init`, and `amdgpu_vm_manager_fini`.
- Fault/PASID APIs include `amdgpu_vm_lock_by_pasid`, `amdgpu_vm_handle_fault`, `amdgpu_vm_update_fault_cache`, and task-info reference helpers.

## Control Flow
VM initialization creates scheduler entities, chooses CPU or SDMA update functions from `vm_update_mode`, allocates and clears the root page directory, initializes fences and locks, creates task info, and stores nonzero PASIDs in the VM manager xarray. Mapping operations validate alignment/range/BO size, create mapping records, insert them in the interval tree and invalid list, and mark always-valid BOs moved. Unmapping removes mappings from valid or invalid lists; valid mappings move to `vm->freed` so page tables can be cleared later.

Page table updates flow through `amdgpu_vm_update_range`: it blocks eviction, prepares the selected update backend, iterates resource or DMA-address segments, selects contiguous or noncontiguous mapping mode, calls `amdgpu_vm_ptes_update`, commits the backend, and optionally arranges TLB flush sequence callbacks/fences. `amdgpu_vm_bo_update` computes PTE flags, syncs against move or VM fences, updates invalid mappings, then transitions the BO state to idle or done.

Command submission support validates evicted BOs, updates moved BOs and PDEs, decides when pipeline sync is needed, and emits ring-level VM flush/PASID/GDS/SPM/cleaner-shader commands in `amdgpu_vm_flush`. Fault handling looks up the VM by PASID, optionally invokes SVM restore for compute, then maps either a dummy page, a silent retry PTE, or a no-retry invalid combination.

Finalization removes PASID mappings, waits for outstanding unlocked/TLB work, frees pending mappings and page tables, destroys entities, releases reserved VMIDs, reports nonzero memory stats, and drops task info.

## Dependencies
This file depends on DRM execution and scheduler infrastructure, TTM resources, dma-fence/dma-resv synchronization, AMDGPU BO/GMC/ring/VMID/KFD/XGMI/dma-buf helpers, SVM restore support, tracepoints, and module parameters such as `amdgpu_vm_size`, `amdgpu_vm_block_size`, `amdgpu_vm_fragment_size`, `amdgpu_vm_update_mode`, and `amdgpu_vm_fault_stop`.

## Integration Points
It is the central integration point for user VA IOCTL paths, command submission, KFD compute VMs, MMU-notifier invalidation, GPU page fault interrupts, VMID reservation, AMDGPU memory statistics, debugfs VM BO reporting, SDMA page-table scheduler setup, and GMC PTE/PDE encoding.

## Risks
Correctness depends on strict locking: root PD reservation, BO reservations, `status_lock`, `eviction_lock`, xarray IRQ locking, and dma-resv fences. Mapping split/replace/unmap logic can leak or double-free mappings if list and interval-tree updates diverge. TLB sequence handling is subtle because CPU updates, SDMA fences, callbacks, TLB fences, and compute flush tracking all interact. Fault handling intentionally writes invalid combinations for compute no-retry behavior, which is ASIC-sensitive. Memory stats can go nonzero at VM teardown if BO state transitions are missed.

## Test/Build Signals
Build signals include successful compilation with DRM scheduler, TTM, KFD/SVM, XGMI, and debugfs conditionals. Runtime signals include VM init/fini without warnings, VA map/unmap/replace IOCTL behavior, command submissions after BO moves or VRAM loss, page fault recovery/no-retry behavior, compute TLB flushes, debugfs VM lists, memory-stat balance at fini, and tracepoints for PTE/PDE updates and VM flushes.
