# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_gart.h

## Purpose
This header defines common GART constants, state, and helper prototypes for AMDGPU memory-management code. It is the shared interface for allocating GART tables and writing GPU aperture mappings.

## Important APIs and Data Structures
Constants define the AMDGPU GPU page size, mask, shift, alignment macro, and number of GPU pages per CPU page. `struct amdgpu_gart` stores the table BO, CPU pointer, CPU/GPU page counts, table size, and default PTE flags. Prototypes cover RAM/VRAM table allocation, initialization, dummy-page teardown, bind/unbind/map helpers, VRAM range mapping, GFX9 MQD mapping, and TLB invalidation.

## Control Flow
The header does not execute code. Callers initialize `adev->gart`, allocate an appropriate backing table, map or unmap ranges as BOs move, invalidate TLBs, and free table resources at teardown.

## Dependencies
It depends on Linux integer types and forward declarations for `struct amdgpu_device` and `struct amdgpu_bo`. The implementation depends on TTM, DMA, GMC, and DRM device lifetime helpers.

## Integration Points
The header is consumed by AMDGPU memory-management, VM, GTT, and hardware IP setup code that needs a common aperture mapping interface. The constants define address granularity used by GEM and VM mapping calculations elsewhere.

## Risks
Changing page-size constants would affect ABI-facing VM math and PTE indexing. `struct amdgpu_gart` fields are device-global state; misuse of `ptr` or `table_size` can corrupt page tables. Callers must pass page counts in the expected CPU-page units for some APIs and GPU-page units for others, as documented in each implementation.

## Test and Build Signals
Compilation of memory-management units validates the interface. Runtime signals include correct GTT BO operation, stable TLB invalidation, and no page-table corruption across suspend/resume, eviction, and GPU reset.
