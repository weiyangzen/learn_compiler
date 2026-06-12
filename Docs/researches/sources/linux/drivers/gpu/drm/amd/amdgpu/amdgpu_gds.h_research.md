# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_gds.h

## Purpose
This header defines AMDGPU state for GDS-related GPU resources: Global Data Share, Global Wave Sync, and Ordered Append. These resources are allocated through GEM-like domains but are not ordinary CPU-mappable buffers.

## Important APIs and Data Structures
`struct amdgpu_gds` tracks memory, GWS, and OA resource sizes, GPU offsets, and backing BOs. `struct amdgpu_gds_reg_offset` records register offsets for programming GDS, GWS, and OA base/size fields. The header forward-declares `struct amdgpu_ring` and `struct amdgpu_bo`.

## Control Flow
There is no executable logic in this header. Hardware setup and command submission code use the stored sizes, offsets, and BO pointers to reserve and program GDS/GWS/OA resources for queues or contexts.

## Dependencies
The header is lightweight and depends only on Linux types plus AMDGPU ring/BO declarations from surrounding code. Actual allocation and programming occur in other AMDGPU modules.

## Integration Points
GEM creation rejects `VM_ALWAYS_VALID` for user-created GDS/GWS/OA BOs and forces no CPU access. Scheduler and ring programming paths use GDS register-offset data when dispatching workloads requiring these resources.

## Risks
Resource-size and offset fields represent scarce hardware state. Incorrect values can overlap contexts or program invalid register ranges. Since the header contains only data declarations, invariants must be enforced by allocation and queue setup code elsewhere.

## Test and Build Signals
Build validation comes from compute/GFX code including this header. Runtime validation requires workloads using GDS/GWS/OA domains, checking allocation failures for oversubscription and correct behavior across context switches and GPU reset.
