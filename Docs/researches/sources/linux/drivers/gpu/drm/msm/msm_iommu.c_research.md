# Research: sources/linux/drivers/gpu/drm/msm/msm_iommu.c

## Purpose
This file implements MSM MMU backends using Linux IOMMU domains and Adreno SMMU per-process page tables. It supports both direct IOMMU mappings and standalone TTBR0 page tables used by GPU private VMs and VM_BIND.

## Important APIs/Data Structures
Key types are `struct msm_iommu` and `struct msm_iommu_pagetable`. Public functions include `msm_iommu_new()`, `msm_iommu_disp_new()`, `msm_iommu_gpu_new()`, `msm_iommu_pagetable_create()`, `msm_iommu_pagetable_params()`, `msm_iommu_pagetable_walk()`, and `msm_iommu_get_geometry()`. `pagetable_funcs` provides preallocation, map, unmap, and destroy hooks for `struct msm_mmu_funcs`; `funcs` provides the direct IOMMU implementation.

## Control Flow
Direct MMUs allocate and attach an IOMMU paging domain, set quirks, and install display or GPU fault handlers. Pagetable creation clones TTBR1 configuration, converts it to TTBR0, optionally installs custom preallocated page-table allocators for user-managed VM_BIND, allocates io-pgtable ops, and enables TTBR0/PRR support in the Adreno SMMU driver. Map/unmap paths walk sg tables, choose page sizes, and unwind partial failures.

## Dependencies
It depends on Linux IOMMU, io-pgtable ARM LPAE ops, Adreno SMMU private hooks, kmem caches, kmemleak, runtime PM, and MSM MMU/trace definitions.

## Integration Points
`msm_gem_vma.c` invokes the `msm_mmu_funcs` map/unmap/prealloc hooks. GPU fault handling can call back into `msm_gpu_fault_crashstate_capture()` through the registered MSM MMU handler. KMS uses `msm_iommu_disp_new()` for display address spaces.

## Risks
Page-table preallocation deliberately overestimates and relies on cleanup to return unused pages. VM_BIND restricts page size to `PAGE_SIZE` to avoid partial block unmap hazards. PRR setup relies on Adreno SMMU hooks and a zeroed page. TLB flushes only run when the IOMMU device is runtime-active.

## Test/Build Signals
Signals include successful IOMMU domain attach, TTBR0 setup, PRR MAP_NULL behavior, page-table walk data in crash dumps, no preallocation leaks, and fault handler invocation for GPU/display IOVA faults.
