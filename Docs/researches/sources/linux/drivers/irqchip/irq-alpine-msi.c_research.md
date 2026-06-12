# Research: sources/linux/drivers/irqchip/irq-alpine-msi.c

## Purpose
This file implements Alpine MSI-X support by allocating GIC SGIs as backing interrupts for PCI MSI/MSI-X delivery.

## Important APIs/data structures
State is held in `struct alpine_msix_data`, including SPI target information and SGI allocation bitmap. Important routines include `alpine_msix_allocate_sgi()`, `alpine_msix_free_sgi()`, `alpine_msix_compose_msi_msg()`, `alpine_msix_gic_domain_alloc()`, `alpine_msix_middle_domain_alloc()`, `alpine_msix_middle_domain_free()`, `alpine_msix_init_domains()`, and `alpine_msix_init()`.

## Control flow
DT init maps the MSI-X controller, parses parent GIC interrupt information, allocates domain state, initializes a middle irqdomain, and installs MSI parent operations. Allocation reserves SGI numbers, allocates corresponding parent GIC interrupts, and wires MSI descriptors to messages. Freeing releases both middle-domain state and SGI bitmap entries.

## Dependencies
The file depends on IRQ chip core, ARM GIC helpers, IRQ MSI library, generic MSI APIs, OF address/IRQ/PCI helpers, PCI MSI, slab allocation, and ARM MSI definitions.

## Integration points
`IRQCHIP_DECLARE(alpine_msix, "al,alpine-msix", alpine_msix_init)` registers DT initialization. The driver integrates with PCI MSI domains and a parent GIC interrupt domain through `msi_parent_ops`.

## Risks
SGI allocation must remain synchronized with IRQ domain allocation/free. MSI message composition must target the correct address/data expected by the Alpine controller. Parent GIC allocation failures need careful rollback to avoid leaked SGIs.

## Test/build signals
Build is controlled by `CONFIG_ALPINE_MSI` with PCI MSI and IRQ MSI library support. Runtime signals include MSI domain creation, PCI devices receiving MSI/MSI-X interrupts, correct multi-vector allocation/free, and no SGI bitmap leaks.
