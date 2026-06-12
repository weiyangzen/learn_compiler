# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_ids.h

## Purpose
`amdgpu_ids.h` declares PASID and VMID management types and APIs for AMDGPU VM submission.

## Important APIs/Data Structures
- `AMDGPU_NUM_VMID` defines 16 hardware VMID slots.
- `struct amdgpu_vmid` stores LRU linkage, active sync fences, last flush fence, owner context, page-directory address, flushed update sequence, reset count, GDS/GWS/OA allocations, PASID, and PASID mapping fence.
- `struct amdgpu_vmid_mgr` stores a per-VMHUB mutex, managed ID count, LRU list, fixed VMID array, and reserved-VMID flag.
- Public APIs cover PASID allocation/free, delayed PASID free, VMID reset, reserved VMID allocation, VMID grabbing for jobs, and manager init/fini.

## Control Flow
The header declares the data passed between VM setup, job submission, and ring scheduling. The implementation initializes per-hub managers, reserves VMID 0 as system VM, tracks active submissions with sync objects, and assigns IDs to jobs.

## Dependencies
It includes Linux types, mutexes, lists, dma fences, and `amdgpu_sync.h`. It forward-declares AMDGPU device, VM, ring, sync, and job types to avoid pulling in larger headers.

## Integration Points
VMIDs are used by command submission, VM flush emission, reset handling, and fault recovery. PASIDs connect GPU VM state to process address spaces and IOMMU-style identifiers. Reserved IDs are used by specialized debug/performance paths.

## Risks
The fixed 16-VMID array must match hardware and implementation assumptions. `struct amdgpu_vmid` stores both resource state and synchronization state, so users must reset or update all relevant fields when reassigning an ID. External callers must respect the per-hub manager lock through the public API rather than mutating fields directly.

## Test/Build Signals
Build signals include all users agreeing on VMID/PASID prototypes. Runtime signals include VMID assignment in submitted jobs, PASID allocation tracepoints, and successful cleanup of sync/fence references at manager finalization.
