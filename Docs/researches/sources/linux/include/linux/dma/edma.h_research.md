# Research: sources/linux/include/linux/dma/edma.h

## Purpose
This header defines platform data and probe hooks for the Synopsys DesignWare eDMA controller.

## Important APIs/Data Structures
Constants define maximum write and read channels. `struct dw_edma_region` describes memory resources. `struct dw_edma_plat_ops` provides optional IRQ vector retrieval. `enum dw_edma_map_format` and `enum dw_edma_chip_flags` describe register map layout and chip capabilities. `struct dw_edma_chip` stores device, IDs, IRQs, channel counts, region descriptors, operation hooks, flags, and private controller data.

## Control Flow
Platform glue fills a `dw_edma_chip` with register regions, channel counts, IRQs, and map format, then calls `dw_edma_probe()`. Remove calls `dw_edma_remove()`. If eDMA support is absent, inline stubs return `-ENODEV` or success for remove.

## Dependencies
It depends on device objects, DMA engine support, register resources, IRQ routing, and `CONFIG_DW_EDMA`.

## Integration Points
It connects PCI/platform enumeration code to the reusable DW eDMA engine core, including embedded and unrolled register layouts.

## Risks
Wrong channel counts or region assignments can expose invalid MMIO. IRQ vector operations must align with actual platform interrupt routing.

## Test/Build Signals
Signals include probe with write/read channels, interrupt-vector lookup, map format coverage, disabled-config stubs, and controller remove cleanup.
