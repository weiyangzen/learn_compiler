# Research: sources/linux/include/linux/pci-ats.h

## Purpose
Declares PCI Address Translation Service, Page Request Interface, and Process Address Space ID helpers.

## Important APIs/Data Structures
ATS APIs include `pci_ats_supported()`, `pci_enable_ats()`, `pci_prepare_ats()`, `pci_disable_ats()`, `pci_ats_queue_depth()`, and `pci_ats_page_aligned()`. PRI APIs include enable, disable, reset, PASID-required query, and support query. PASID APIs enable/disable PASID and query features, maximum PASIDs, and status.

## Control Flow
When each feature is configured, calls dispatch to real PCI implementations. Without the feature, inline stubs return false or negative errors such as `-ENODEV` and `-EINVAL`, with disable functions becoming no-ops.

## Dependencies
Includes `linux/pci.h` for `struct pci_dev` and PCI capability context.

## Integration Points
IOMMU, VFIO, device drivers, and PCI core code use these helpers to enable translated DMA, page requests, and PASID-tagged transactions.

## Risks
ATS/PRI/PASID affect device memory translation and isolation. Enabling them without IOMMU support or correct page-size/request-depth negotiation can break DMA isolation. Disabled stubs require callers to handle error returns.

## Test/Build Signals
Build coverage should toggle `CONFIG_PCI_ATS`, `CONFIG_PCI_PRI`, and `CONFIG_PCI_PASID`. Runtime signals include capability detection, enable/disable sequencing, queue depth reporting, and IOMMU integration tests.
