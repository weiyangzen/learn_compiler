# Research: sources/linux/drivers/gpu/drm/msm/msm_mmu.h

## Purpose
This header defines the MSM MMU abstraction shared by GEM VM, GPU, display KMS, and IOMMU backend code.

## Important APIs/Data Structures
The main interface is `struct msm_mmu_funcs`, with hooks for detach, page-table preallocation count/allocate/cleanup, map, unmap, destroy, and stall control. `enum msm_mmu_type` distinguishes GPUMMU, direct IOMMU, and IOMMU page-table backends. `struct msm_mmu_prealloc` tracks preallocated page-table pages, and `struct msm_mmu` stores the function table, device, fault handler, backend type, and active preallocation pointer.

## Control Flow
The inline `msm_mmu_init()` fills base fields for backend constructors. `msm_mmu_set_fault_handler()` installs callback state used by backend fault handlers. The header declares constructors and query helpers implemented by `msm_iommu.c`.

## Dependencies
It depends on Linux IOMMU types and forward declarations for MSM GPU/MMU users.

## Integration Points
`msm_gem_vma.c` drives map/unmap and preallocation through this interface. `msm_iommu.c` implements the IOMMU backends. GPU and KMS code install fault handlers and request GPU/display MMUs through the declared constructors.

## Risks
Callers must check function availability for optional preallocation/stall hooks depending on backend type. `mmu->prealloc` is valid only while a VM_BIND job is running under `msm_gem_vm::mmu_lock`. Fault handler callback data is untyped and must match the installed handler.

## Test/Build Signals
Build signals include all backends providing required hooks. Runtime signals include map/unmap success, fault callbacks reaching GPU/KMS handlers, and preallocation accounting matching cleanup.
