# Research: sources/linux/include/linux/msi.h

## Purpose
`msi.h` defines internal Message Signaled Interrupt data structures and domain APIs for interrupt core, PCI/MSI core, MSI domain implementations, and low-level IOMMU/VFIO-style users.

## Important APIs/Data Structures
Important types include architecture MSI message shadow structs, `struct msi_msg`, `irq_write_msi_msg_t`, `struct pci_msi_desc`, `union msi_domain_cookie`, `struct msi_desc_data`, `struct msi_desc`, descriptor filters, `struct msi_dev_domain`, `struct msi_domain_ops`, `struct msi_domain_info`, `struct msi_domain_template`, MSI domain flags, and `struct msi_parent_ops`. APIs cover cached message retrieval, descriptor locking/iteration/insertion/freeing, IOMMU MSI address overrides, domain creation/removal/matching, IRQ allocation/freeing, platform MSI allocation, affinity setup, sysfs population, PCI MSI message access/masking, and RID mapping.

## Control Flow
MSI-capable devices get MSI descriptor storage, descriptors are inserted and associated with irq domains, domains allocate virtual IRQs and initialize MSI messages, callbacks program hardware, and free paths tear descriptors and IRQ mappings down. PCI and platform paths layer bus-specific data over the generic descriptor model.

## Dependencies
It depends on irqdomain definitions, CPU masks, public MSI API definitions, irq core structures, architecture MSI definitions, optional irqhandler/sysfs/PCI/IOMMU support, and xarray storage through device MSI internals.

## Integration Points
Used by generic IRQ/MSI core, PCI MSI/MSI-X, platform MSI, hierarchical irqdomains, interrupt controllers, IOMMU MSI remapping, VFIO/NTB exceptions, and sysfs IRQ attribute exposure.

## Risks
The header explicitly warns regular drivers not to store MSI descriptors. Descriptor iteration requires the MSI descriptor mutex. Address programming with IOMMU shifts must preserve low address bits correctly. Domain flags are split between generic and parent-maskable capabilities.

## Test/Build Signals
Build with generic MSI, PCI MSI, IOMMU MSI, sysfs, and architecture fallback variants. Runtime signals include MSI/MSI-X allocation/free, affinity changes, suspend/resume message restore, interrupt delivery, PCI masking/unmasking, and dynamic MSI-X allocation.
