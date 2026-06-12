# Research: sources/linux/drivers/pci/controller/pci-xgene.c

## Purpose
This file implements the APM X-Gene PCIe root complex driver. It provides custom config-space access, sets outbound and inbound address translations, initializes clocks and controller registers, reports link state, and registers a PCI host bridge for device-tree systems plus ECAM ops for ACPI quirk paths.

## Important APIs/data structures
`struct xgene_pcie` stores the device node, device, clock, CSR base, config base, config physical address, link state, and controller version. `xgene_pcie_ops` provides device-tree config access. `xgene_v1_pcie_ecam_ops` and `xgene_v2_pcie_ecam_ops` provide ACPI ECAM initialization and config ops. Translation helpers configure OMR outbound windows, PIM inbound mappings, RC BAR masks, and CFGBAR/CFGCTL.

## Control flow
Device-tree probe first checks that the optional X-Gene MSI controller has registered its MSI domain, allocates the host bridge, maps named `csr` and `cfg` resources, enables the controller clock, clears firmware translation setup, programs the root bridge vendor/device ID, maps outbound windows from PCI host bridge resources, parses `dma-ranges` into inbound regions, checks link state, installs PCI ops, and calls `pci_host_probe()`.

Config access hides root-complex BAR0/BAR1 from enumeration, rejects nonzero devfns on the root bus, programs the RTDID register with target BDF for non-root transactions, chooses type 0 or type 1 config base, and uses 32-bit generic reads with sub-dword extraction. For v1 controllers, reads mask out RRS Software Visibility support to avoid an enumeration retry bug.

## Dependencies
The driver depends on clocks, platform resources, OF PCI ranges and DMA ranges, PCI host bridge APIs, PCI ECAM APIs, optional ACPI quirk support, IRQ domain lookup for MSI readiness, and low-level MMIO accessors.

## Integration points
The OF driver matches `apm,xgene-pcie` and is built in. ACPI quirk paths can use `xgene_v1_pcie_ecam_ops` or `xgene_v2_pcie_ecam_ops`. The driver coordinates with `pci-xgene-msi.c` by deferring host probe when `CONFIG_PCI_XGENE_MSI` is enabled and the `apm,xgene1-msi` domain is not ready.

## Risks
Inbound region selection supports only three hardware regions with size-dependent constraints; invalid `dma-ranges` are warned and skipped. Config reads require RTDID programming before each access and hide RC BARs because they are used for translation. The v1 RRS quirk is essential for non-existent devices. This local source snapshot includes duplicated assignment text in one ACPI init section, so compile checks are needed.

## Test/build signals
Build signals include `builtin_platform_driver(xgene_pcie_driver)`, exported ACPI ECAM ops under quirk guards, and the OF match table. Runtime signals include MSI probe deferral messages, link state logs such as `(rc) link down` or `xN gen-M link up`, warnings for invalid inbound ranges, and successful enumeration via `pci_host_probe()`.
