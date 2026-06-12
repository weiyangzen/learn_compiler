# Research: sources/linux/drivers/irqchip/irq-ls1x.c

## Purpose
This driver supports the Loongson-1 interrupt controller. It exposes 32 interrupt inputs under a single chained parent IRQ and programs enable, clear, polarity, and edge registers through generic IRQ chip support.

## Important APIs/Data Structures
`struct ls1x_intc_priv` stores the IRQ domain and MMIO base. The driver uses an irq generic chip with two chip types: one for level interrupts and one for edge interrupts. `ls_intc_set_type()` programs `LS_REG_INTC_EDGE` and `LS_REG_INTC_POL` and switches to the alternate chip type when needed.

## Control Flow
`ls1x_intc_of_init()` allocates state, maps registers, parses a parent IRQ, creates a 32-entry linear domain, allocates generic chips, masks all IRQs, clears pending bits, defaults polarity to high-level, configures chip type callbacks, and installs `ls1x_chained_handle_irq()`. The handler reads status masked by enable bits, reports spurious if empty, and forwards each set bit to the domain.

## Dependencies
It uses OF address/IRQ helpers, chained IRQ helpers, irqdomain generic chip infrastructure, and raw MMIO register access.

## Integration Points
The driver is registered by `IRQCHIP_DECLARE(ls1x_intc, "loongson,ls1x-intc", ls1x_intc_of_init)`. Consumers use the controller's domain for 32 local interrupt sources.

## Risks
Parent IRQ parsing failure leaves no controller. The chip type count and trigger setup must stay aligned with `irq_setup_alt_chip()`. Register read-modify-write in `ls_intc_set_bit()` is not protected by an explicit lock.

## Test/Build Signals
Signals include successful generic chip allocation, correct level/edge switching, masked status dispatch, and no stale pending bits after initial clear.
