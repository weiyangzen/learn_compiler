# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_iommu_v2.c

## Purpose
`etnaviv_iommu_v2.c` implements second-generation Etnaviv MMU contexts with per-context master/slave page tables, optional secure-mode PTA programming, and helpers for exposing MMUv2 page-table addresses.

## Important APIs/Data Structures
`struct etnaviv_iommuv2_context` embeds the generic context and adds a PTA `id`, one MTLB page, and up to 1024 lazily allocated STLB pages. PTE flags include present, exception, and writeable bits. Public items include `etnaviv_iommuv2_ops`, `etnaviv_iommuv2_context_alloc()`, `etnaviv_iommuv2_get_mtlb_addr()`, and `etnaviv_iommuv2_get_pta_id()`.

## Control Flow
Allocation reserves a PTA slot in the global bitmap, allocates and initializes the MTLB with exception entries, records the MTLB in the global PTA array, and initializes `drm_mm` over nearly 4 GiB excluding page zero. Mapping computes MTLB/STLB indexes from the IOVA, allocates the STLB on demand, and writes a PTE containing physical address and permissions. Restore either programs MMUv2 directly in non-secure mode or programs PTA/safe-address registers and triggers a PTA load through the FE in kernel security mode.

## Dependencies
It depends on DMA write-combined allocations, `vzalloc`, `state.xml.h` and `state_hi.xml.h` MMUv2 registers, command-buffer MMU configuration helpers, and `gpu_write()`/`gpu_read()`.

## Integration Points
Generic MMU code selects MMUv2 when the GPU identity advertises `chipMinorFeatures1_MMU_VERSION`. Submit softpin is allowed only with MMUv2.

## Risks
PTA slot exhaustion limits contexts. STLBs are lazily allocated, so map can fail mid-operation and must be unwound by generic code. Secure and non-secure restore paths program different registers; unsupported security modes only warn. Physical-address high bits are limited by the PTE encoding.

## Test/Build Signals
Build should cover both 32-bit and 64-bit physical address configurations. Runtime signals include softpin support, successful context switches, MMU fault dumps with MMUv2 status, valid page-table dumps, and secure-mode PTA loading on capable cores.
