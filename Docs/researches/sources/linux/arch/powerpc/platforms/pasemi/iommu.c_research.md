# Research: sources/linux/arch/powerpc/platforms/pasemi/iommu.c

## Purpose
Implements the PA Semi IOB IOMMU translation table and early DMA setup policy. It provides page mapping/unmapping operations and decides when PCI devices should use the platform IOMMU.

## Important APIs/Data Structures
Defines `iobmap_build()`, `iobmap_free()`, `iommu_table_iobmap_setup()`, `pci_dma_bus_setup_pasemi()`, `pci_dma_dev_setup_pasemi()`, `iob_init()`, and `iommu_init_early_pasemi()`. Core state includes the mapped IOB register base, L2 table memory, empty-entry values, and `struct iommu_table iommu_table_iobmap`.

## Control Flow
Early init decides whether the IOMMU is disabled, locates the IOB device-tree node, maps registers, derives addressing mode parameters, allocates translation tables, installs table ops, and enables address translation in hardware. Later PCI bus/device DMA setup hooks choose whether a bus or device uses the IOMMU based on firmware mode, hypervisor presence, and the DMA-force configuration.

## Dependencies
Depends on generic PowerPC IOMMU infrastructure, memblock allocation, firmware feature flags, PCI topology, and PA Semi IOB register semantics. It also interacts with the broader machine bring-up in `setup.c`.

## Integration Points
Initialized from `pas_probe()` in `setup.c`, and referenced by PA Semi PCI/DMA clients through the standard PowerPC DMA setup callbacks. It is a foundational piece for correct DMA addressing on systems with limited direct mappings or hypervisor constraints.

## Risks
IOMMU table math is sensitive to page size, address range, and cacheability bits, so mistakes can corrupt DMA transactions system-wide. The policy logic around LPAR and forced-IOMMU modes also changes device behavior significantly and can introduce performance or correctness regressions.

## Test/Build Signals
Build signal is successful compilation with generic IOMMU support. Runtime signal is correct early IOB initialization, stable DMA for PCI and on-chip devices, and expected differences between direct and IOMMU-backed DMA paths depending on configuration and firmware environment.
