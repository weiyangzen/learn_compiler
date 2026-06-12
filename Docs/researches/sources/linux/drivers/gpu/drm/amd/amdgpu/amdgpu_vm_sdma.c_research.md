# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_vm_sdma.c

## Purpose
`amdgpu_vm_sdma.c` implements the SDMA/GPU backend for AMDGPU page table updates. It builds indirect buffer jobs on VM page-table scheduler entities to write or copy PTE/PDE entries using hardware packet functions supplied by the VM manager.

## Important APIs/Data Structures
- `amdgpu_vm_sdma_funcs` exports `map_table`, `prepare`, `update`, and `commit` as a `struct amdgpu_vm_update_funcs` backend.
- `AMDGPU_VM_SDMA_MIN_NUM_DW` and `AMDGPU_VM_SDMA_MAX_NUM_DW` bound IB allocation sizes.
- `amdgpu_vm_sdma_alloc_job()` creates immediate or delayed VM jobs and initializes remaining DW accounting.
- `amdgpu_vm_sdma_set_ptes()` emits write/set PTE packets.
- `amdgpu_vm_sdma_copy_ptes()` copies PTE values staged at the end of the IB.

## Control Flow
Mapping a table allocates GART backing for the table BO. Prepare allocates an initial job on either the immediate or delayed VM scheduler entity and pushes sync fences into the job. Updates first add dependencies for kernel fences on the target table BO. If the IB has little space left, the current job is committed and a new one allocated. For linear mappings without `pages_addr`, the backend emits direct set/write commands. For scattered DMA-address mappings, it stages computed PTE values at the tail of the IB, emits copy commands, advances offsets, and loops until all entries are covered. Commit pads the IB, increments `tlb_seq` when needed, submits the job, records unlocked or root-reservation fences, and optionally returns a non-pipelined fence for delayed updates.

## Dependencies
The file depends on AMDGPU jobs, rings, VM PTE packet functions in `adev->vm_manager.vm_pte_funcs`, scheduler entities in `struct amdgpu_vm`, dma-resv fence iteration, tracepoints, and GART mapping through TTM.

## Integration Points
This is the default VM update path when CPU updates are not selected. It integrates with SDMA page queues or SDMA ring schedulers configured by `amdgpu_sdma_set_vm_pte_scheds`, with VM range walking in `amdgpu_vm.c`, and with page table operations in `amdgpu_vm_pt.c`.

## Risks
IB DW accounting must remain accurate because PTE staging uses the end of the IB while commands grow from the front. The backend assumes `vm_pte_funcs` are initialized and match the SDMA ring packet format. Delayed updates on shared queues set `DRM_SCHED_FENCE_DONT_PIPELINE` to preserve TLB flush ordering; removing this can expose stale translations. Dependency insertion must not race BO moves.

## Test/Build Signals
Signals include successful SDMA VM update jobs, valid GART mappings for PT BOs, tracepoints for PTE copy/set operations, correct returned fences for delayed updates, no IB length warnings, and successful VM map/unmap workloads when CPU update mode is disabled.
