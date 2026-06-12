# Research: sources/linux/include/linux/irqnr.h

## Purpose
This header declares APIs and iteration macros for the global Linux IRQ number space.

## Important APIs and Data Structures
APIs include `irq_get_nr_irqs()`, `irq_set_nr_irqs()`, `irq_to_desc()`, and `irq_get_next_irq()`. Iteration macros are `for_each_irq_desc()`, `for_each_active_irq()`, and `for_each_irq_nr()`.

## Control Flow
Callers iterate from an offset through active IRQ descriptors or through the configured numeric IRQ range. Descriptor iteration resolves each IRQ number through `irq_to_desc()`.

## Dependencies
The header depends on `struct irq_desc` being defined elsewhere and the core IRQ number allocator maintaining the global count.

## Integration Points
It integrates with proc/debug reporting, interrupt accounting, initialization, and maintenance paths that need to walk IRQ descriptors or numeric IRQ IDs.

## Risks
Iteration macros can observe sparse spaces; callers must tolerate missing descriptors. Changing the global IRQ count affects allocation and reporting loops.

## Test/Build Signals
Tests should cover sparse and dense IRQ descriptor configurations, active IRQ iteration, and boundary behavior after dynamic IRQ allocation.
