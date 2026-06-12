# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_vm_tlb_fence.c

## Purpose
`amdgpu_vm_tlb_fence.c` creates asynchronous dma-fences that represent completion of a PASID-scoped GPU TLB flush. It is used when page table updates have already happened but page-table memory must remain protected until the corresponding TLB invalidation is complete.

## Important APIs/Data Structures
- `struct amdgpu_tlb_fence` embeds a `dma_fence`, AMDGPU device pointer, dependency fence, work item, spinlock, and PASID.
- `amdgpu_tlb_fence_ops` supplies driver and timeline names.
- `amdgpu_vm_tlb_fence_create()` is the public constructor used by the VM update path.
- `amdgpu_tlb_fence_work()` waits on the dependency, flushes GPU TLB by PASID, sets fence error on failure, signals the fence, and drops its self-reference.

## Control Flow
When a TLB fence is requested, the code allocates an `amdgpu_tlb_fence`. If allocation fails, it synchronously waits for the dependency, performs the TLB flush, and returns a stub fence because PDE/PTE updates cannot be rolled back. On success, it stores the dependency, initializes a work item and fence using the VM TLB fence context and current TLB sequence, takes an extra fence reference for the worker, schedules work, and replaces the caller's fence pointer with the new fence. The worker serializes after the dependency, executes `amdgpu_gmc_flush_gpu_tlb_pasid`, signals the fence, and releases resources.

## Dependencies
The file depends on Linux dma-fence and workqueue APIs, AMDGPU GMC TLB flushing, and VM PASID/TLB sequence state from `amdgpu_vm.h`.

## Integration Points
`amdgpu_vm_tlb_fence_create()` is called from the VM TLB flush path when `vm->need_tlb_fence` is true and the update is not an unlocked invalidation. The created fence is added to the root PD reservation object by the caller to keep PD/PT resources alive through the flush.

## Risks
The workqueue is the generic system workqueue, with a TODO noting that a separate queue may be needed. Since allocation failure falls back to synchronous flushing, callers can block unexpectedly under memory pressure. Flush failures only become fence errors after updates were already written. PASID is stored as `uint16_t`, so callers must ensure PASIDs fit the expected range.

## Test/Build Signals
Signals include successful TLB fence creation under VM updates that require TLB fences, proper ordering after dependency fences, no premature page-table frees, visible fence errors when PASID flush fails, and absence of workqueue lifetime leaks during VM teardown.
