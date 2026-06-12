# Research: sources/linux/include/linux/irq_poll.h

## Purpose
This header declares the IRQ polling helper used for interrupt-mitigation style polling loops. It allows a poll callback to be scheduled, completed, enabled, and disabled with a weight budget.

## Important APIs and Data Structures
`struct irq_poll` contains a list node, state bits, weight, and `irq_poll_fn *poll`. State bits are `IRQ_POLL_F_SCHED` and `IRQ_POLL_F_DISABLE`. Public APIs are `irq_poll_sched()`, `irq_poll_init()`, `irq_poll_complete()`, `irq_poll_enable()`, and `irq_poll_disable()`.

## Control Flow
Callers initialize an `irq_poll` item with a callback and budget, schedule it when interrupt work should be polled, process work in the callback, then complete or disable the item as needed.

## Dependencies
The header assumes list infrastructure is visible to users and uses generic kernel integer/state primitives.

## Integration Points
It integrates with drivers that switch from direct interrupt handling to budgeted polling to reduce interrupt pressure.

## Risks
Incorrect state transitions can double-schedule or complete inactive poll items. Poll callbacks must honor the budget to avoid starving other work.

## Test/Build Signals
Tests should cover init, schedule, completion, disable/enable cycles, and callback budget behavior under repeated interrupt events.
