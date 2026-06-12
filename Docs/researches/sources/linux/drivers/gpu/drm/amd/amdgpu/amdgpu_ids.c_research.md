# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_ids.c

## Purpose
`amdgpu_ids.c` manages PASIDs and VMIDs. PASIDs are globally allocated process address-space identifiers, while VMIDs are per-VMHUB hardware identifiers used to bind page tables and resource state for GPU submissions.

## Important APIs/Data Structures
- PASID APIs: `amdgpu_pasid_alloc`, `amdgpu_pasid_free`, `amdgpu_pasid_free_delayed`, and `amdgpu_pasid_mgr_cleanup`.
- VMID APIs: `amdgpu_vmid_grab`, `amdgpu_vmid_uses_reserved`, `amdgpu_vmid_alloc_reserved`, `amdgpu_vmid_free_reserved`, `amdgpu_vmid_reset`, `amdgpu_vmid_reset_all`, `amdgpu_vmid_mgr_init`, and `amdgpu_vmid_mgr_fini`.
- Internal helpers decide GDS/GWS/OA switch requirements, VMID compatibility, idle ID availability, reserved ID assignment, and used-ID reuse.
- `amdgpu_pasid_xa` is a global xarray allocator with cyclic allocation and IRQ-safe locking.

## Control Flow
PASID allocation rejects zero-bit ranges, then calls `xa_alloc_cyclic_irq` over IDs `[1, 2^bits - 1]`. Delayed free gets a singleton reservation fence; if present, it registers a callback that frees the PASID after the fence signals, otherwise it frees immediately or falls back to blocking waits under allocation failure.

VMID grabbing locks the per-hub manager, first finds an idle VMID or returns a fence to wait on for fairness. Reserved VMs use their reserved ID and decide whether flushing is needed from owner, compatibility, update sequence, and last-flush context. Non-reserved VMs try to reuse a compatible existing ID, otherwise use the idle one. The selected ID is linked to the job fence, moved in LRU order, and updated with GDS/GWS/OA, page-directory address, owner, PASID, flush sequence, and job VMID.

## Dependencies
The file includes `amdgpu_ids.h`, xarray, dma-fence-array, `amdgpu.h`, and `amdgpu_trace.h`. It depends on DMA reservation/fence APIs, AMDGPU sync objects, VM TLB sequence helpers, ring VM hub identifiers, GPU reset counter, KFD VMID reservation boundaries, and tracepoints.

## Integration Points
IB scheduling and job submission need VMIDs before emitting VM flushes. VM management uses PASIDs for process address spaces and fault handling. Reserved VMIDs support debugging/SPM-style workflows. Reset code calls VMID reset helpers to force later flushes. PASID delayed free integrates with BO reservation fences.

## Risks
VMID reuse must consider page-directory address, pending page-table updates, GDS/GWS/OA state, last flush context, and concurrent flush policy. Fairness relies on `ring->vmid_wait`; mishandling fences can starve contexts. Reserved VMID allocation removes an ID from LRU and must be freed to restore capacity. PASID delayed free can block as a last resort under OOM.

## Test/Build Signals
Runtime signals include PASID trace allocation/free events, VM grab trace events, correct VM fault PASID matching, no VMID starvation under load, and clean VMID manager teardown with all fences released. Build signals include xarray and DMA fence callback API compatibility.
