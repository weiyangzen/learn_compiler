# Research: sources/linux/drivers/irqchip/irq-owl-sirq.c

## Purpose
This driver implements the Actions Semi Owl SIRQ controller, a small hierarchical interrupt controller that adapts three external interrupt lines to a parent GIC.

## Important APIs/data structures
- `struct owl_sirq_params` describes whether EXTCTL registers are shared and where each SIRQ register lives.
- `struct owl_sirq_chip_data` stores SoC parameters, MMIO base, lock, and parent SPI numbers.
- `owl_sirq_set_type()` programs level/edge polarity conversion before forwarding a parent-compatible type.
- `owl_sirq_domain_alloc()` creates child IRQs and allocates matching GIC parent IRQs.

## Control flow
Initialization finds the parent domain, allocates chip data, maps registers, parses the three parent interrupts, selects the external interrupt clock, and creates a three-entry hierarchical domain. Child allocation translates two-cell SIRQ specifiers, normalizes falling/low requests to rising/high for the GIC, installs `owl_sirq_chip`, and forwards allocation to the parent. Mask, unmask, EOI, and type callbacks update EXTCTL bits under a raw spinlock and then call parent chip helpers.

## Dependencies
The file depends on OF address and IRQ parsing, hierarchical IRQ domains, GIC interrupt binding constants, bitfield helpers, and parent irqchip callbacks.

## Integration points
Compatible strings select S500/S700 shared-register layout or S900 per-line register layout. The driver sits between devices using SIRQ lines and the GIC parent domain, translating unsupported active-low and falling-edge semantics into hardware conversion plus parent active-high/rising semantics.

## Risks
Only three lines are supported, and parent interrupt parsing requires exactly three GIC-style cells. Incorrect shared-register bitfield handling can corrupt adjacent SIRQ configuration. Edge-triggered EOI writes the pending bit locally before parent EOI, so hardware semantics must match that clear method.

## Test/build signals
Expected build coverage includes `CONFIG_IRQ_DOMAIN_HIERARCHY` and GIC binding headers. Runtime signals include successful parent domain lookup, three parsed parent interrupts, correct type programming for low/falling requests, and interrupt delivery through the parent GIC.
