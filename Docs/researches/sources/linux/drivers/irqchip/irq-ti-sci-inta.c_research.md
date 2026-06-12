# Research: sources/linux/drivers/irqchip/irq-ti-sci-inta.c

## Purpose
This file implements the Texas Instruments K3 Interrupt Aggregator (INTA) over the TI SCI protocol. It exposes an MSI domain where device events are mapped through global events into virtual interrupts (VINTs), then chained to a parent interrupt controller.

## Important APIs/Data Structures
`struct ti_sci_inta_irq_domain` stores TI SCI handles/resources, VINT list and mutex, MMIO base, platform device, TI SCI device ID, and unmapped-event source list. `struct ti_sci_inta_vint_desc` tracks one VINT, parent virq, event bitmap, and up to 64 event descriptors. `struct ti_sci_inta_event_desc` maps hwirq to global event and VINT bit. The file defines both an IRQ domain and an MSI domain.

## Control Flow
Probe finds the parent domain, obtains TI SCI handle/resources for VINTs and global events, maps registers, reads unmapped event sources, creates the IRQ domain, and creates the MSI domain. Domain allocation only installs IRQ data; actual VINT/event resource allocation occurs in `irq_request_resources()` to avoid allocation deadlock. The chained VINT handler reads masked status and dispatches each active event hwirq. Mask/unmask/ack write VINT event bit registers.

## Dependencies
The driver depends on TI SCI resource and RM IRQ ops, OF properties (`ti,sci`, `ti,sci-dev-id`, optional ranges and unmapped sources), MSI infrastructure, irqdomain, chained IRQ handling, and parent GIC/router domains.

## Integration Points
Compatible string is `ti,sci-inta`. It integrates with platform MSI consumers using `ti_sci_inta_msi_create_irq_domain()`, and can chain either directly to GIC or through an interrupt router depending on the parent node.

## Risks
Resource lifetime is split between domain allocation and request/release resources. Exhausted VINT/global-event pools return allocation failures. Unmapped event sources require substituting the INTA TI SCI device ID. The file contains a duplicated local declaration in `ti_sci_inta_manage_event()`, which is a build-level issue to verify.

## Test/Build Signals
Build signal is `module_platform_driver`. Runtime validation includes MSI allocation/free, event map set/free SCI calls, VINT sharing up to 64 events, level MSI type handling, and chained dispatch from parent VINT IRQs.
