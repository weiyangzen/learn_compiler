# Research: sources/linux/include/linux/soc/ti/ti_sci_inta_msi.h

## Purpose
Declares TI K3 TI-SCI INTA MSI helper APIs for creating MSI IRQ domains and allocating interrupts from TI SCI resources.

## Important APIs/Data Structures
`ti_sci_inta_msi_create_irq_domain()` creates an IRQ domain from a firmware node, MSI domain info, and parent domain. `ti_sci_inta_msi_domain_alloc_irqs()` allocates IRQs for a device from a `struct ti_sci_resource`.

## Control Flow
An interrupt aggregator driver creates an MSI domain during initialization. Client devices allocate interrupts from TI SCI-managed resources through the domain helper.

## Dependencies
Depends on Linux MSI domain APIs, TI SCI protocol/resource types, fwnode handles, devices, and parent IRQ domains.

## Integration Points
K3 interrupt aggregator and device drivers use these helpers to translate TI SCI resource allocations into Linux MSI IRQs.

## Risks
Resource ranges must match firmware ownership. Allocating outside the provided TI SCI resource can fail or conflict. MSI parent/domain setup must exist before device allocation.

## Test/Build Signals
Build signals are TI SCI INTA/MSI users compiling. Runtime signals include IRQ domain creation success, device IRQ allocation, and interrupts delivered through the parent domain.
