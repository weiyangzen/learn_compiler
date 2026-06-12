# Research: sources/linux/arch/powerpc/include/asm/device.h

## Purpose
Extends generic Linux device and platform-device structures with PowerPC-specific DMA, IOMMU, PCI, and EEH metadata.

## Important APIs/data structures
`struct dev_archdata` holds `dma_offset`, optional `iommu_table_base`, optional `pci_data`, optional EEH device pointer `edev`, optional `fail_iommu` fault injection state, and optional SR-IOV metadata. `struct pdev_archdata` adds a `dma_mask` and a private pointer used for NVDIMM PMU teardown.

## Control flow
The header defines storage only. Subsystems populate or consult these fields during DMA translation, IOMMU setup, PCI discovery, EEH recovery, or fault injection.

## Dependencies
Relies on forward declarations for `device_node`, `pci_dn`, and `iommu_table`, and on config symbols `CONFIG_PPC64`, `CONFIG_EEH`, `CONFIG_FAIL_IOMMU`, and `CONFIG_PCI_IOV`.

## Integration points
Consumed by generic `struct device` users through the `archdata` field, especially DMA/IOMMU and PCI layers on PowerPC.

## Risks
This is shared cross-subsystem storage. Comments note that field additions must consider MacIO code, which implies layout assumptions in older platform code.

## Test/build signals
Build signals are successful inclusion by DMA, PCI, and platform drivers. Runtime confidence comes from correct DMA offsets, IOMMU mappings, EEH association, and platform-device teardown paths.
