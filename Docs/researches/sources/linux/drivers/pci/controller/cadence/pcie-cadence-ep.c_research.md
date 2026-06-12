# Research: sources/linux/drivers/pci/controller/cadence/pcie-cadence-ep.c

## Purpose
This is the generic Cadence endpoint controller implementation. It exposes Cadence endpoint hardware to the Linux PCI endpoint controller framework, configuring endpoint headers, BARs, outbound mappings, MSI/MSI-X/INTx interrupts, virtual functions, and endpoint start/link enable.

## Important APIs and Data Structures
`struct cdns_pcie_ep` and `struct cdns_pcie_epf` are defined in `pcie-cadence.h` and populated here. `cdns_pcie_epc_ops` is the central exported operation table with `.write_header`, `.set_bar`, `.clear_bar`, `.map_addr`, `.unmap_addr`, MSI/MSI-X accessors, `.raise_irq`, `.map_msi_irq`, `.start`, and `.get_features`. Feature tables advertise MSI/MSI-X support and alignment differences for PFs and VFs. Constants reserve outbound region 0 for IRQ writes and define special cached IRQ address markers.

## Control Flow
`cdns_pcie_ep_setup()` maps the `"reg"` resource, records the `"mem"` aperture, sizes outbound region tracking, disables all functions except function 0, creates a `pci_epc`, allocates per-function and per-VF bookkeeping, initializes endpoint memory, reserves a 128 KiB IRQ window, marks outbound region 0 as used, applies detect-quiet quirk, initializes the spinlock, and notifies endpoint core readiness. BAR setup computes a power-of-two aperture, programs LM BAR config, maps inbound BAR address registers, and records the `pci_epf_bar`. Outbound address mapping finds a free region and calls `cdns_pcie_set_outbound_region()`. IRQ paths synthesize INTx normal messages, MSI memory writes, MSI mapping data, or MSI-X table-driven writes through the reserved outbound region. `cdns_pcie_ep_start()` enables function bits, fixes ARI next-function state, optionally clears FLR capability, and starts the link.

## Dependencies
This file depends on Cadence LGA register macros, common capability search helpers in `pcie-cadence.c`, PCI endpoint framework APIs, and the common outbound region helpers. SR-IOV VF mapping depends on the SR-IOV extended capability fields programmed in endpoint config space.

## Integration Points
Platform wrappers such as TI J721E or generic Cadence platform EP allocate `struct cdns_pcie_ep` and call `cdns_pcie_ep_setup()`. Endpoint function drivers interact only with the `pci_epc` operations registered here. Interrupt delivery integrates with host-programmed MSI/MSI-X capability state in endpoint config space.

## Risks
Region 0 is reserved for IRQ writes; allocation bugs can corrupt interrupt delivery. VF handling is constrained: only VF #1 has a directly writable VF device ID path, and SR-IOV offsets must be valid. BAR size/aperture arithmetic assumes nonzero sizes and correct flags. INTx toggles PCI_STATUS under a spinlock because host and endpoint can race on the same register field. MSI-X send assumes the selected BAR has a valid mapped table.

## Test and Build Signals
Build requires `CONFIG_PCIE_CADENCE_EP`. Runtime validation should bind an endpoint function, configure PF/VF BARs, map/unmap outbound memory, raise INTx/MSI/MSI-X, verify SR-IOV capability behavior, start link, and exercise disable cleanup through `pci_epc_mem_free_addr()` and `pci_epc_mem_exit()`.
