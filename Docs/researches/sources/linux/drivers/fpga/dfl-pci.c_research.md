# Research: sources/linux/drivers/fpga/dfl-pci.c

## Purpose
This PCI driver discovers Intel/Silicom PCIe FPGA devices that expose Device Feature Lists and hands their MMIO/IRQ description to the DFL core. It also coordinates SR-IOV port release and assignment by switching DFL ports between PF and VF access modes.

## Important APIs/Data Structures
`struct cci_drvdata` stores the enumerated `struct dfl_fpga_cdev`. The PCI ID table covers legacy integrated FPGA, PAC N3000/D5005, Silicom N5010/N5011, and Intel DFL PF/VF device IDs. `find_dfls_by_vsec()` parses Intel vendor-specific capability `PCI_VSEC_ID_INTEL_DFLS`; `find_dfls_by_default()` falls back to BAR0 FME/Port probing. IRQs are mapped through a temporary MSI-X vector table passed to `dfl_fpga_enum_info_add_irq()`.

## Control Flow
Probe enables the PCI device with managed PCI helpers, sets bus mastering, configures a 64-bit or 32-bit DMA mask, initializes driver data, then calls `cci_enumerate_feature_devs()`. Enumeration allocates DFL enum info, allocates MSI-X vectors when present, finds one or more DFL ranges by VSEC or default BAR0 layout, and calls `dfl_fpga_feature_devs_enumerate()`. Removal disables SR-IOV on PFs and removes DFL feature devices.

## Dependencies
The file depends on PCI core services, DMA mask setup, MSI-X vector allocation, DFL core enumeration, and DFL header helpers from `dfl.h`. It assumes BAR resources contain valid DFL headers and that VSEC records do not overlap or point beyond BAR length.

## Integration Points
`dfl_fpga_enum_info_alloc()`, `dfl_fpga_enum_info_add_dfl()`, `dfl_fpga_enum_info_add_irq()`, and `dfl_fpga_feature_devs_enumerate()` are the handoff to the shared DFL framework. `cci_pci_sriov_configure()` calls `dfl_fpga_cdev_config_ports_vf()` before enabling VFs and `dfl_fpga_cdev_config_ports_pf()` after disabling VFs.

## Risks
Malformed VSEC data can reject enumeration; fallback discovery only understands BAR0 FME/Port layout. SR-IOV setup requires the number of released ports to match requested VFs, so userspace must release ports first. IRQ table entries are only valid after MSI-X allocation and must be freed on failed enumeration.

## Test/Build Signals
Build signals include PCI, DFL core, and matching vendor/device IDs. Runtime signals include successful probe logs, platform children under the DFL region, allocated MSI-X vectors, VSEC fallback behavior on older cards, and SR-IOV enable/disable returning expected VF counts.
