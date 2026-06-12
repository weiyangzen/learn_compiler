# Research: sources/linux/drivers/irqchip/irq-idt3243x.c

## Purpose
This file implements the IDT/Renesas 79RC3243x 32-line PIC as a cascaded interrupt controller.

## Important APIs/Data Structures
`struct idt_pic_data` stores the MMIO base, irqdomain, and generic chip pointer. `idt_irq_dispatch()` is the chained parent handler. The generic chip uses `IDT_PIC_IRQ_MASK` with set-bit masking and clear-bit unmasking.

## Control Flow
Initialization maps the parent IRQ, maps registers, creates a linear 32-line irqdomain, allocates one generic chip, sets the mask register callbacks, masks all lines, caches the all-masked state, and installs the chained handler. Dispatch reads pending bits, removes masked bits using `mask_cache`, and handles each remaining highest set bit through the domain.

## Dependencies
The driver depends on OF address/IRQ parsing, chained IRQ helpers, generic irqchip infrastructure, and IDT PIC MMIO registers.

## Integration Points
`IRQCHIP_DECLARE(idt_pic, "idt,32434-pic", ...)` binds the DT node. Child interrupt consumers map through the linear domain and parent IRQ cascade.

## Risks
The pending calculation relies on the generic chip `mask_cache` matching hardware mask state. Initialization is early-only with no remove path. If the parent IRQ is misdescribed, no child interrupt can be delivered.

## Test/Build Signals
Build signals are generic irqchip and OF irqchip support. Runtime signals are successful domain/generic-chip allocation, correct masking of all lines at boot, and child IRQ delivery without "Failed to initialize" errors.
