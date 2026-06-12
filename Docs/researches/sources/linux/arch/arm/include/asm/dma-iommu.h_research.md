# Research: sources/linux/arch/arm/include/asm/dma-iommu.h

## Purpose
Defines ARM-specific constants, types, and helper interfaces for dma iommu.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `arm_iommu_release_mapping`, `arm_iommu_attach_device`, `arm_iommu_detach_device`.
- Important data structures include structs `dma_iommu_mapping`.
- Notable macros or constants include `ASMARM_DMA_IOMMU_H`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is thin in the header itself: helpers such as `arm_iommu_release_mapping`, `arm_iommu_attach_device`, `arm_iommu_detach_device` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `linux/mm_types.h`, `linux/scatterlist.h`, `linux/kref.h`.
- Struct-level dependencies visible here include `dma_iommu_mapping`; some are full definitions while others are forward declarations used to keep coupling low.

## Integration Points
- Integration sits in the ARM memory-management pipeline, from early page-table construction through runtime mapping, fault, and cache-maintenance paths.
- Key integration hooks visible in this file are `arm_iommu_release_mapping`, `arm_iommu_attach_device`, `arm_iommu_detach_device`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Address-space interpretation is sensitive here; mixing physical, virtual, DMA, or MMIO addresses incorrectly would produce subtle breakage.

## Test/Build Signals
- Header guard `ASMARM_DMA_IOMMU_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.
