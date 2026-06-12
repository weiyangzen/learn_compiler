# Research: sources/linux/arch/sparc/kernel/iommu_common.h

## Purpose
Defines shared SPARC64 IOMMU geometry constants and a helper for scatter-gather boundary checking used by the common IOMMU allocator and DMA mapping code.

## Important APIs/Data Structures
- Declares page geometry constants: `IO_PAGE_SHIFT`, `IO_PAGE_SIZE`, `IO_PAGE_MASK`, and `IO_PAGE_ALIGN`.
- Declares table sizing constants `IO_TSB_ENTRIES` and `IO_TSB_SIZE`.
- `SG_ENT_PHYS_ADDRESS()` maps a scatterlist entry to a physical address.
- `is_span_boundary()` computes whether extending a merged SG segment would cross an IOMMU span boundary.

## Control Flow
- Pure header logic: `is_span_boundary()` calculates page count from the existing output segment plus the next input segment and forwards to `iommu_is_span_boundary()`.

## Dependencies
- Includes Linux scatterlist/device/iommu-helper headers and `<asm/iommu.h>`.

## Integration Points
- Shared by `iommu.c` and related SPARC IOMMU code to keep page-size and boundary rules consistent.

## Risks
- These constants are architecture contracts; changing them would ripple into page-table encoding, allocator assumptions, and DMA boundary logic.

## Test/Build Signals
- Build signal is successful inclusion wherever IOMMU code compiles.
- Runtime signals are indirect: correct SG coalescing and DMA boundary handling in `iommu.c`.
