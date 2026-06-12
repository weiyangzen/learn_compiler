# Research: sources/linux/drivers/uio/uio_pci_generic_sva.c

## Purpose
This file implements a generic PCI UIO driver variant intended for PCI Express devices using IOMMU Shared Virtual Addressing. It exposes PCI BARs through UIO and binds the opened userspace process address space to the device to obtain a PASID.

## Important APIs and Data Structures
`struct uio_pci_sva_dev` holds the PCI device, embedded `uio_info`, an `iommu_sva` handle, and the current PASID. `uio_pci_sva_open()` detaches an existing IOMMU domain if present, calls `iommu_sva_bind_device()` for `current->mm`, records `iommu_sva_get_pasid()`, and stores the handle. `uio_pci_sva_release()` unbinds the SVA handle. `pasid_show()` exports the PASID as a read-only PCI device attribute.

## Control Flow
Probe enables the PCI device, sets a 64-bit DMA mask, enables bus mastering, allocates one MSI/MSI-X vector if possible, allocates driver state, fills UIO callbacks and BAR memory maps, registers the UIO device, and stores PCI driver data. Open establishes SVA for the calling process. Release tears down SVA. Remove releases PCI resources, disables the device, and frees state.

## Dependencies
The file depends on PCI, DMA mask APIs, MSI/MSI-X allocation, UIO, and IOMMU SVA support. It has no static PCI IDs, so devices are expected to be manually bound like other generic UIO drivers.

## Integration Points
It integrates with UIO through `devm_uio_register_device()`, with PCI sysfs through a `pasid` device attribute group, and with the IOMMU subsystem through SVA bind/unbind calls. Userspace consumes `/dev/uio*`, BAR maps, and the PASID attribute.

## Risks
The lifetime handling is risky: state is allocated with `devm_kzalloc()` but manually freed on error/remove, and no `pci_request_regions()` call is visible despite `pci_release_regions()` in remove. IRQ allocation lacks matching vector free in remove. SVA open detaches an existing domain without a restoration path, and release does not guard against a missing or failed bind handle.

## Test and Build Signals
Build coverage requires IOMMU SVA symbols, PCI, DMA, and UIO. Runtime signals include successful dynamic binding, PASID visibility after open, clean bind/unbind across repeated opens, BAR maps for memory resources, and sanitizer or fault-injection coverage for probe and remove lifetime paths.
