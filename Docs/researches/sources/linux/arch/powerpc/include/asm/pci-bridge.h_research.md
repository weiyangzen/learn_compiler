# Research: sources/linux/arch/powerpc/include/asm/pci-bridge.h

## Purpose
Defines the host-bridge abstraction for PowerPC PCI, including controller operations, host bridge state, early config-space access, and OF/EEH/IOMMU-related per-device metadata.

## Important APIs/data structures
- `struct pci_controller_ops` contains bridge hooks for DMA setup, probing, device enable/disable, MSI, shutdown, and IOMMU grouping.
- `struct pci_controller` models a PHB: bus numbers, resources, config-space windows, quirk flags, DMA windows, domains, and IRQ/IOMMU objects.
- PPC64-only `struct pci_dn` links device-tree nodes to PCI-specific metadata, PE numbers, EEH state, and SR-IOV expansion data.
- Helpers include `pci_bus_to_host()`, `pci_create_OF_bus_map()`, `PCI_DN()`, and config-access prototypes such as `early_read_config_*()` and `indirect_*_config()`.

## Control flow
Bridge discovery populates a `pci_controller`, early boot may use the early config helpers before generic PCI probing is up, and normal runtime operations dispatch bridge-specific behavior through `controller_ops`.

## Dependencies
Depends on Linux PCI/resource/list/NUMA/IOMMU types and optional EEH/MSI/SR-IOV support.

## Integration points
Central to PowerPC PCI bring-up, OF scanning, host-bridge probing, DMA setup, and EEH/IOMMU integration.

## Risks
This file encodes bridge quirks and per-platform indirect-config semantics. The `indirect_type` flags are particularly error-prone because they change how config cycles are generated.

## Test/build signals
Signals include PowerPC PCI builds, early boot config-space access, OF-to-PCI enumeration, and EEH/SR-IOV/host-bridge management on PPC64.
