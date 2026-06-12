# Research: sources/linux/drivers/pci/controller/pcie-xilinx.c

## Purpose
This file implements the classic Xilinx AXI PCIe host controller driver. It maps controller ECAM/config registers, validates config accesses, initializes bridge interrupts, provides legacy INTx and MSI domains, decodes the root-port interrupt FIFO, and registers a PCI host bridge.

## Important APIs/Data Structures
`struct xilinx_pcie` stores the device, register base, 128-vector MSI bitmap, allocation lock, MSI domain, legacy INTx domain, and resource list. `xilinx_pcie_ops` provides generic ECAM config access through `xilinx_pcie_map_bus()`. IRQ pieces include `xilinx_msi_bottom_chip`, `xilinx_msi_domain_ops`, `xilinx_msi_parent_ops`, and `intx_domain_ops`.

## Control Flow
Probe allocates the host bridge, initializes the MSI allocation lock, maps the controller resource, requests the main shared interrupt, initializes the port, creates IRQ domains, sets bridge sysdata/ops, and calls `pci_host_probe()`. Config mapping permits only devfn 0 on the root bus and rejects downstream access when link status is down. The main interrupt handler reads decode and mask registers, logs link/error events, clears error FIFO entries for AER severities, decodes INTx or MSI through `RPIFR1/RPIFR2`, clears the interrupt FIFO, dispatches the selected domain, logs slave/master errors, and writes back IDR status.

## Dependencies
Dependencies include PCI host bridge and generic config APIs, OF address/IRQ parsing, MSI parent-domain helpers, IRQ domains, and `pci-ecam.h` offset macros. This file has its own interrupt bit masks rather than using `pcie-xilinx-common.h`.

## Integration Points
The driver matches `xlnx,axi-pcie-host-1.00.a`. Device tree supplies one MMIO resource, one interrupt, and a child interrupt-controller node for INTx. MSI programming writes the physical page containing the driver private structure into controller MSI base registers, and composed MSI messages use that same page-aligned address.

## Risks
The top-level MSI ack is intentionally empty because the shared interrupt handler clears status; moving ack logic requires care. MSI target address derived from `virt_to_phys(pcie)` is unusual and assumes a suitable physical address for MSI writes. Interrupt status is `IDR & IMR`, so the mask register appears to act as enable bits; incorrect assumptions about polarity would break dispatch. Link checks before config access are racy.

## Test/Build Signals
Runtime signals include `PCIe Link is UP/DOWN`, IRQ request failures, INTx/MSI domain failures, and detailed warning messages for decoded errors. Tests should enumerate a downstream endpoint, exercise config access with link up/down, deliver INTx and MSI, trigger/observe error FIFO clearing, and validate cleanup if `pci_host_probe()` fails.
