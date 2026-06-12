# Research: sources/linux/drivers/pci/controller/pcie-xilinx-dma-pl.c

## Purpose
This file implements Xilinx XDMA and QDMA PL PCIe host bridge support. It provides ECAM config access, bridge initialization, MSI delivery through low/high status IRQs, INTx and root-event domains, variant-specific register base handling, and host bridge probing.

## Important APIs/Data Structures
`struct pl_dma_pcie` stores device state, bridge/config MMIO, physical MSI target base, ECAM window, INTx/event domains, MSI state, parent IRQs, spinlock, and variant pointer. `struct xilinx_msi` owns a 64-vector bitmap, parent MSI domain, lock, and two MSI IRQ lines. `struct xilinx_pl_dma_variant` selects XDMA versus QDMA behavior. Key ops are `xilinx_pl_dma_pcie_ops` and the IRQ-domain ops for MSI, INTx, and events.

## Control Flow
Probe allocates a host bridge, gets the bus range and variant data, creates the ECAM window, optionally remaps the QDMA `breg` resource, requests MSI low/high IRQs, initializes bridge interrupts and MSI masks, creates IRQ domains, requests event/INTx IRQs, and calls `pci_host_probe()`. Config mapping rejects downstream access when the link is down and uses a separate config base for QDMA. MSI handlers loop over low or high status registers, clear each bit, find the Linux IRQ mapping, and dispatch it. Event handling reads `IDR & IMR`, dispatches the event domain, and clears status.

## Dependencies
The file depends on PCI ECAM helpers, MSI parent-domain helpers, IRQ domains, OF resources, and shared interrupt number definitions from `pcie-xilinx-common.h`.

## Integration Points
Compatible strings `xlnx,xdma-host-3.00` and `xlnx,qdma-host-3.00` select variants. The PCI core receives `bridge->sysdata = port` and the driver's ECAM ops. Device MSI configuration uses the physical bridge base as the MSI target address. Root-event and INTx Linux IRQs are created from the child interrupt-controller node, while MSI uses platform IRQ names `msi0` and `msi1`.

## Risks
The probe currently assigns `err = xilinx_pl_dma_pcie_setup_irq(port)` but does not immediately branch on that value before calling `pci_host_probe()`, so setup errors may be overwritten or delayed. Link-up checking before ECAM access is inherently racy and the comment notes a downstream PIO after link-down can be unrecoverable. QDMA offset handling must be applied consistently or bridge registers are read from the wrong base. MSI bitmap memory is allocated with `kzalloc()` and removed through IRQ-domain cleanup but not separately freed in the visible failure helper.

## Test/Build Signals
Build requires MSI and ECAM support plus the shared Xilinx header. Runtime signals include link up/down messages, MSI IRQ request failures, event-domain mapping failures, and host probe failures. Tests should validate XDMA and QDMA config access, MSI vectors across both low/high banks, INTx, root-event diagnostics, link-down config rejection, and error handling when IRQ setup fails.
