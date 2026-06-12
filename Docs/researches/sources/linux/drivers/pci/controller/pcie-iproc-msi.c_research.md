# Research: sources/linux/drivers/pci/controller/pcie-iproc-msi.c

## Purpose
This file implements the event-queue-based MSI controller used by some Broadcom iProc PCIe hosts when MSI is not supplied by an external interrupt controller. It creates a PCI MSI parent domain, allocates vectors from hardware event queues, composes endpoint MSI messages, and dispatches queue entries from chained GIC interrupts.

## Important APIs/Data Structures
`struct iproc_msi` owns the MSI controller state: parent `iproc_pcie`, register offset table, MSI groups, GIC interrupt count, CPU count, allocation bitmap, IRQ domain, coherent event-queue memory, DMA address, and MSI target address. `struct iproc_msi_grp` binds one GIC interrupt to one hardware event queue. Register offset tables `iproc_msi_reg_paxb` and `iproc_msi_reg_paxc` describe PAXB and PAXC MSI layouts.

The bottom irq chip `iproc_msi_bottom_irq_chip` provides `irq_set_affinity` and `irq_compose_msi_msg`. The `msi_parent_ops` allow generic PCI/MSI domain creation via `msi_create_parent_irq_domain()`.

## Control Flow
`iproc_msi_init()` validates that the MSI node is compatible with `brcm,iproc-msi` and has `msi-controller`, prevents double initialization, allocates state, records `pcie->base_addr` as the MSI target, counts OF IRQs, normalizes them against possible CPU count, selects register layout by iProc type, allocates the vector bitmap and groups, maps each OF interrupt, allocates coherent event-queue memory, creates the parent IRQ domain, installs chained handlers and IRQ affinity for each online CPU, then enables MSI hardware registers.

Allocation reserves vector regions sized by `nr_cpus * nr_irqs`; on multicore systems multi-vector MSI requests are rejected. Affinity changes adjust the hwirq within the canonical CPU group instead of reprogramming endpoint-visible vector identity. The chained handler reads queue head/tail pointers, decodes queued MSI data into canonical hwirqs, dispatches them with `generic_handle_domain_irq()`, and advances the hardware head pointer. Exit disables MSI hardware, removes chained handlers, removes the domain, frees coherent memory, and disposes IRQ mappings.

## Dependencies
The file depends on OF interrupt parsing, IRQ domains, generic MSI library helpers, chained IRQ support, DMA coherent allocation, CPU masks, and the iProc common state in `pcie-iproc.h`. It is compiled only when `CONFIG_PCIE_IPROC_MSI` enables the non-stub declarations in the header.

## Integration Points
`iproc_pcie_msi_enable()` in `pcie-iproc.c` calls `iproc_msi_init()` after resolving `msi-parent` or `msi-map`. The MSI node must be the internal iProc MSI controller; otherwise initialization returns `-ENODEV` so the common driver can fall back to external MSI handling. Endpoints receive MSI messages whose address points into the programmed MSI write region and whose data encodes the event-queue hwirq.

## Risks
The design assumes the number of GIC interrupts is at least the number of possible CPUs and can be reduced to a multiple of CPU count. Affinity logic depends on canonical hwirq math, so changes to vector layout can break routing. Event queues are fixed at 64 entries; sustained interrupt storms could expose overflow behavior outside this file. PAXC and PAXB have different register memory-region layouts, and using the wrong `iproc_pcie_type` makes MSI programming invalid. The global `iproc_msi_parent_ops.supported_flags` is modified for single-CPU multi-MSI support.

## Test/Build Signals
Build requires PCI MSI, IRQ MSI library, OF IRQ, DMA, and iProc symbols. Runtime logs of interest include missing GIC interrupts, insufficient IRQs for affinity, reduced interrupt count warnings, incompatible interface errors, and failed MSI domain creation. Functional tests should cover single-vector MSI, MSI-X, affinity changes on multicore systems, teardown/reprobe, and both PAXB and PAXC register layouts.
