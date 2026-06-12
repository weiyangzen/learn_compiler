# Research: sources/linux/drivers/irqchip/irq-ingenic.c

## Purpose
This file implements the main Ingenic XBurst SoC interrupt controller, supporting one-chip and two-chip variants with 32 or 64 interrupt lines.

## Important APIs/Data Structures
`struct ingenic_intc_data` stores the MMIO base, irqdomain, and number of 32-line chips. Generic irqchips are allocated per 32-line block with enable, disable, mask-ack, and wake callbacks.

## Control Flow
Initialization maps the parent IRQ, associates handler data, maps the controller registers, creates a linear domain sized by chip count, allocates generic chips, configures each chip's register base and callbacks, masks all IRQs, and requests the parent IRQ as a no-suspend cascade. The cascade handler iterates over each chip, reads pending bits, and dispatches each active bit through the shared domain.

## Dependencies
The driver depends on OF address/IRQ parsing, generic irqchip support, raw MMIO register access, and a parent cascade interrupt.

## Integration Points
`IRQCHIP_DECLARE()` entries select one-chip setup for JZ4740/JZ4725B and two-chip setup for JZ4760/JZ4770/JZ4775/JZ4780. Child devices map through the controller's linear irqdomain.

## Risks
The requested cascade IRQ passes `NULL` dev_id while handler state is stored with `irq_set_handler_data()`, so changes to that pattern would affect dispatch. Wake support relies on generic chip wake handling. Early setup has explicit unwind for mapping/domain failures but no runtime remove path.

## Test/Build Signals
Build signals are OF irqchip and generic irqchip support. Runtime signals include parent cascade request success, masked boot state, correct pending-bit dispatch across one or two chips, and working wake masking through `irq_gc_set_wake`.
