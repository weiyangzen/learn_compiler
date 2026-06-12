# Research: sources/linux/drivers/pci/Kconfig

## Purpose
This Kconfig file defines top-level PCI subsystem configuration. It enables PCI core support, selects optional PCI/PCIe features, exposes user choices for MSI, quirks, ATS/PRI/PASID/IOV, peer-to-peer DMA, TSM/DOE, VGA arbitration, and sources subordinate Kconfig menus for PCIe, hotplug, controllers, endpoint, switch, and power-control support.

## Important APIs and Data Structures
- `menuconfig PCI` is the root user-visible switch for PCI support, gated by `HAVE_PCI` and `MMU`.
- Helper symbols include `HAVE_PCI`, `FORCE_PCI`, `GENERIC_PCI_IOMAP`, `PCI_DOMAINS`, `PCI_DOMAINS_GENERIC`, `PCI_LOCKLESS_CONFIG`, and `PCI_ECAM`.
- Feature symbols include `PCI_MSI`, `PCI_QUIRKS`, `PCI_STUB`, `PCI_IOV`, `PCI_ATS`, `PCI_PRI`, `PCI_PASID`, `PCI_DOE`, `PCI_TSM`, `PCIE_TPH`, `PCI_P2PDMA`, `PCI_HYPERV`, `PCI_DYNAMIC_OF_NODES`, `VGA_ARB`, and `VGA_ARB_MAX_GPUS`.
- The PCIe bus tuning choice defines `PCIE_BUS_TUNE_OFF`, `PCIE_BUS_DEFAULT`, `PCIE_BUS_SAFE`, `PCIE_BUS_PERFORMANCE`, and `PCIE_BUS_PEER2PEER`.

## Control Flow
Kconfig evaluation starts with architecture selection of `HAVE_PCI` or `FORCE_PCI`. If `PCI` is enabled, the file exposes feature toggles and choice blocks, then sources subordinate menus. `select` relationships turn on support libraries such as generic MSI IRQ handling, ATS for IOV/PRI/PASID, DOE for TSM, and NLS for PCI labels.

## Dependencies
Dependencies tie features to architecture and subsystem availability: examples include `MMU` for PCI, `DEBUG_KERNEL` for `PCI_DEBUG`, `PCI_IOV` for PF stub and realloc detection, `ZONE_DEVICE` and `64BIT` for P2PDMA, Xen and Hyper-V dependencies for frontend drivers, OF for dynamic nodes, and LED class support for NPEM.

## Integration Points
The resulting symbols drive `drivers/pci/Makefile` object selection and conditional code in PCI core files such as `access.c`, `ats.c`, and many controller drivers. Sourced files extend the PCI configuration tree for PCIe services, hotplug, host controllers, endpoints, switches, and power control.

## Risks
Incorrect `select` or `depends on` relationships can create impossible builds, missing support libraries, or silently unavailable features. Security-sensitive options such as TSM/IDE/DOE and IOMMU-facing ATS/PRI/PASID need dependency accuracy. Compile-time PCIe bus tuning can affect performance and hotplug/P2PDMA behavior if defaults are changed.

## Test and Build Signals
Validation should include `allnoconfig`, `defconfig`, architecture configs with and without PCI, `COMPILE_TEST` controller builds, and combinations of `PCI_IOV`, `PCI_PRI`, `PCI_PASID`, `PCI_DOE`, `PCI_TSM`, and `VGA_ARB`. Menu visibility and generated `.config` symbol selections are primary test signals.
