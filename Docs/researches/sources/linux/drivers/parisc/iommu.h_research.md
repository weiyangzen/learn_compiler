# Research: sources/linux/drivers/parisc/iommu.h

## Purpose
`iommu.h` is the local PA-RISC driver header that connects PCI host bus adapter devices to IOMMU controller state. It provides helpers to find `pci_hba_data` from a Linux device and declares CCIO/SBA resource and IOMMU APIs.

## Important APIs/Data Structures
- `parisc_walk_tree()` returns cached `pci_hba_data` from `dev->platform_data`, walking parent devices if needed and caching the result.
- `GET_IOC()` returns the `struct ioc *` IOMMU pointer from the found HBA data.
- CCIO functions are declared when `CONFIG_IOMMU_CCIO` is enabled; otherwise they map to generic resource helpers and null IOMMU lookup.
- `sba_get_iommu()` is declared for SBA-backed PCI HBA drivers.

## Control Flow
The inline helpers execute during DMA map operations or resource setup. `GET_IOC()` delegates to `parisc_walk_tree()`, handles missing HBA data by returning `NULL`, and otherwise returns `pdata->iommu`.

## Dependencies
The header depends on Linux PCI types, `struct pci_hba_data` from PA-RISC PCI headers, Linux resource APIs through macro fallbacks, and the external CCIO/SBA implementations.

## Integration Points
`eisa.c`, `hppb.c`, `lba_pci.c`, and `sba_iommu.c` include this header. PCI and EISA host bridge setup uses the resource helpers, while DMA mapping uses `GET_IOC()` to locate the correct IOMMU for a device below an HBA.

## Risks
Caching `platform_data` into child devices assumes the HBA platform data remains valid for the lifetime of descendants. Missing platform data leads to null IOMMU returns, which DMA code must handle. The non-CCIO macro fallback changes resource ownership semantics depending on configuration.

## Test/Build Signals
Compile coverage should include CCIO-enabled and CCIO-disabled builds. Runtime signals are successful DMA mapping through `GET_IOC()` for PCI children and correct resource insertion paths for EISA/HP-PB/LBA setups.
