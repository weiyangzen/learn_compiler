# Research: sources/linux/drivers/irqchip/irq-vt8500.c

## Purpose
This file implements the VIA/WonderMedia VT8500 interrupt controller. It supports a primary root controller and optional chained secondary controllers, each with 64 interrupt lines.

## Important APIs/Data Structures
`struct vt8500_irq_data` stores MMIO base and irq domain. `vt8500_irq_chip` implements ack, mask, unmask, and trigger type callbacks. The destination-control registers encode IRQ/FIQ routing, enable state, and edge/level trigger mode.

## Control Flow
`vt8500_irq_init()` allocates state, maps registers, creates a 64-entry domain, initializes hardware with rotating IRQ priority and disabled IRQ routing, then either chains listed parent IRQs or installs the root handler. Handling reads the current highest-priority interrupt, validates hwirq 63 against status state, and dispatches through the domain.

## Dependencies
The driver depends on OF address/IRQ helpers, ARM root IRQ handler support, chained IRQ handling, irqdomain linear mapping, and direct byte/word MMIO access.

## Integration Points
Compatible string is `via,vt8500-intc`. If the node has parent interrupts, it operates as a slave; otherwise it becomes the primary interrupt controller.

## Risks
Low-level trigger mode is explicitly rejected. Hwirq 63 requires special validation because the highest-priority register defaults to 63. Trigger changes update handler type, so incorrect firmware trigger flags can produce wrong dispatch semantics.

## Test/Build Signals
Build signal is early `IRQCHIP_DECLARE`. Runtime validation should cover primary and chained modes, hwirq 63 spurious filtering, mask/unmask destination-control writes, and high/rising/falling trigger programming.
