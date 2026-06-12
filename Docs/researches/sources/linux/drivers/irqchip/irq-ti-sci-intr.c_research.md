# Research: sources/linux/drivers/irqchip/irq-ti-sci-intr.c

## Purpose
This file implements the Texas Instruments K3 Interrupt Router (INTR) over the TI SCI protocol. It maps input hwirqs to allocated output IRQ resources and forwards them to a parent interrupt domain.

## Important APIs/Data Structures
`struct ti_sci_intr_irq_domain` stores the TI SCI handle, output IRQ resource pool, device pointer, TI SCI device ID, and optional global trigger type. `ti_sci_intr_irq_chip` forwards eoi/mask/unmask/type/retrigger/affinity operations to the parent. `ti_sci_intr_irq_domain_ops` provides translate, alloc, and free.

## Control Flow
Probe finds the parent domain, reads optional global trigger type, obtains the TI SCI handle and output IRQ resource pool, then creates a hierarchical domain. Allocation translates the child fwspec, allocates a free output IRQ, translates it through optional `ti,interrupt-ranges`, builds the parent fwspec for GIC or another router, allocates the parent IRQ, and asks system firmware to connect input to output via `set_irq()`. Freeing reverses the firmware map, releases the output resource, frees parent IRQs, and resets IRQ data.

## Dependencies
The driver depends on OF parent discovery, TI SCI RM IRQ ops, TI SCI resource assignment, hierarchical irqdomain APIs, and parent interrupt controller bindings.

## Integration Points
Compatible string is `ti,sci-intr`. Parent nodes may be `arm,gic-v3` or another TI interrupt router. Trigger type can be global via `ti,intr-trigger-type` or per-line via the second interrupt cell.

## Risks
Resource exhaustion in `out_irqs` prevents allocation. Incorrect `ti,interrupt-ranges` mapping misroutes parent hwirqs. Freeing assumes one IRQ at a time and uses `chip_data` to recover the allocated output IRQ. Module author metadata has a likely typo in the email domain, but it does not affect behavior.

## Test/Build Signals
Build signal is `module_platform_driver`. Runtime validation should cover direct GIC and router-parent configurations, global and per-line trigger types, firmware set/free calls, and allocation failure cleanup.
