# Research: sources/linux/drivers/pci/controller/mobiveil/pcie-mobiveil-host.c

## Purpose
This file implements the shared Mobiveil PCIe host-controller layer. It maps config resources, validates config-space accesses, initializes outbound/inbound windows, sets up INTx and MSI IRQ domains, handles integrated interrupts, brings up the link, and calls the generic PCI host probe.

## Important APIs and Data Structures
The file operates on `struct mobiveil_pcie`, `struct mobiveil_root_port`, and `struct mobiveil_msi` from `pcie-mobiveil.h`. Key exported functions are `mobiveil_host_init()` and `mobiveil_pcie_host_probe()`. Important local objects include `mobiveil_pcie_ops`, INTx `intx_irq_chip`, MSI parent ops, and IRQ domain ops for INTx and MSI allocation.

## Control Flow
`mobiveil_pcie_host_probe()` parses DT resources, checks that the root port has a bridge header, initializes host windows, initializes interrupts, assigns bridge sysdata and config ops, waits for link-up, and calls `pci_host_probe()`. Host initialization programs bus numbers, command bits, PIO enables, one outbound config window, one inbound memory window, all DT I/O and memory ranges, and the bridge class code. Config mapping returns CSR space for the root bus and updates outbound window 0 with BDF for endpoint config space. The integrated ISR handles INTx from PAB status and MSI data from the APB MSI FIFO.

## Dependencies
The file depends on the shared Mobiveil CSR/window helpers, Linux PCI host bridge APIs, OF PCI parsing, irqdomain, chained IRQ handling, MSI library parent-domain support, and platform resources named `config_axi_slave`, `csr_axi_slave`, and `apb_csr` for the integrated interrupt path.

## Integration Points
Generic and platform-specific wrappers allocate the host bridge and then call `mobiveil_pcie_host_probe()`. Platform wrappers may override `rp->ops->interrupt_init`; otherwise this file uses integrated interrupts. The PCI core uses `bridge->ops` for config reads/writes and the MSI/INTx domains for downstream interrupt routing.

## Risks
Config access relies on `pci_lock` serialization while reprogramming outbound window 0. MSI is limited to `PCI_NUM_MSI` vectors. The integrated ISR drains MSI status by dummy-reading address registers, which must match hardware FIFO semantics. `mobiveil_pcie_valid_device()` enforces a single downstream device and would hide broader topologies.

## Test and Build Signals
Build signals include successful compilation with `IRQ_MSI_LIB`, MSI, and PCI host APIs. Runtime signals include mapped resources, bridge-header detection, window programming without exceeding limits, INTx/MSI domain creation, link-up from `mobiveil_bringup_link()`, and successful `pci_host_probe()`.
