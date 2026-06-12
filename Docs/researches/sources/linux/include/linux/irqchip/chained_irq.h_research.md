# Research: sources/linux/include/linux/irqchip/chained_irq.h

## Purpose
This header provides inline helpers for chained interrupt handlers. It centralizes the standard enter/exit sequence around parent IRQ chips.

## Important APIs and Data Structures
The public helpers are `chained_irq_enter(struct irq_chip *chip, struct irq_desc *desc)` and `chained_irq_exit(struct irq_chip *chip, struct irq_desc *desc)`.

## Control Flow
A chained handler calls `chained_irq_enter()` before demultiplexing child interrupts and `chained_irq_exit()` after finishing. The helpers mask/ack or EOI parent interrupts according to the parent chip callbacks and IRQ core expectations.

## Dependencies
It depends on IRQ descriptor and IRQ chip interfaces.

## Integration Points
It is used by GPIO and secondary interrupt controllers that are wired behind a parent IRQ.

## Risks
Skipping the helpers or calling them in the wrong order can leave the parent interrupt masked, unacknowledged, or prematurely re-enabled.

## Test/Build Signals
Tests should cover cascaded controllers with level and edge parent interrupts, nested child delivery, and no parent interrupt storms after chained handling.
