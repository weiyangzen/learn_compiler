# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_mes_ctx.h

## Purpose
`amdgpu_mes_ctx.h` defines memory layouts for MES context metadata used by test and queue context handling. It reserves per-ring ring buffers, metadata save areas, writeback slots, IB test storage, and gang ID bookkeeping for GFX, compute, and SDMA queues.

## Important APIs/Data Structures
- Offset enums define writeback slot roles: RPTR, WPTR, fence, conditional execution, trail fence, and layout offsets for ring/IB/padding.
- Ring limits are `AMDGPU_MES_CTX_MAX_GFX_RINGS`, `AMDGPU_MES_CTX_MAX_COMPUTE_RINGS`, `AMDGPU_MES_CTX_MAX_SDMA_RINGS`, and aggregate `AMDGPU_MES_CTX_MAX_RINGS`.
- `struct amdgpu_wb_slot` provides eight dwords of writeback data.
- `struct amdgpu_mes_ctx_meta_data` lays out page-aligned metadata blocks for GFX, compute, and SDMA rings.
- `struct amdgpu_mes_ctx_data` stores the metadata BO, GPU/MC addresses, VA mapping, CPU pointer, and gang IDs.
- MES fence queue flag/mask constants reserve high bits for MES queue IDs.

## Control Flow
The header has no executable flow. It defines fixed layouts allocated and populated by MES/user-queue or test code. The page-aligned nested structs are intended to be GPU-visible and stable for firmware or queue setup consumption.

## Dependencies
It includes `v10_structs.h` for GFX10 metadata structures. It assumes page size, alignment attributes, AMDGPU BO/VA types, and hardware IP constants are available from surrounding includes.

## Integration Points
MES context allocation and IB tests use these layouts to create per-ring queue context memory. GFX context save area, compute HPD memory, SDMA CSA memory, and writeback slots integrate with firmware queue scheduling and test submissions.

## Risks
The layout is ABI-like for firmware and hardware; padding and alignment must not be changed casually. The header duplicates `AMDGPU_FENCE_MES_QUEUE_FLAG` and mask definitions, which can create maintenance risk. Fixed ring counts may limit future hardware unless updated with all layout consumers.

## Test/Build Signals
Builds should validate structure references from MES context users. Runtime tests should verify metadata BO allocation/mapping, GPU-visible offsets, ring/IB test execution, gang ID assignment, and firmware compatibility for all queue types.
