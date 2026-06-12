# Research: sources/linux/arch/s390/include/asm/pci_dma.h

## Purpose
Defines the zPCI DMA translation-table format and sizing constants used by the s390 IOMMU/DMA implementation.

## Important APIs/data structures
Important content includes the `enum zpci_ioat_dtype`, flag macros such as `ZPCI_IOTA_STO_FLAG`, table geometry constants like `ZPCI_TABLE_BITS`, `ZPCI_PT_BITS`, `ZPCI_RF_SHIFT`, and the counter structure `struct zpci_iommu_ctrs`. `zpci_get_iommu_ctrs()` exposes per-device DMA statistics.

## Control flow
There is no direct runtime logic here. The macros describe how software constructs IOTA, region/segment/page-table entries, and how it decodes indices and protection/validity bits during DMA map/unmap flows.

## Dependencies
Relies on page-size and storage-key definitions from the surrounding architecture MM layer.

## Integration points
Consumed by zPCI DMA/IOMMU code that builds IOATs and translation tables for devices described by `struct zpci_dev`.

## Risks
This file defines hardware-facing bit layouts. A wrong shift, mask, or flag would silently produce broken DMA address translation. Since table formats are layered, one arithmetic error can poison many map/unmap operations.

## Test/build signals
Signals come from successful DMA mapping, unmapping, and translation invalidation on zPCI devices, plus sane IOMMU counter behavior. Pure compilation provides little assurance.
