# Research: sources/linux/kernel/irq/internals.h

## Purpose
Defines private IRQ subsystem state bits, helper declarations, lock wrappers, and inline state manipulation used only by files under `kernel/irq/`.

## Important APIs/data structures
Defines `IRQTF_*` threaded-handler bits, `IRQS_*` descriptor internal state bits, `IRQ_RESEND`/`IRQ_NORESEND`, `IRQ_START_FORCE`/`IRQ_START_COND`, descriptor lock guard helpers, `for_each_action_of_desc()`, `irqd_set()`/`irqd_clear()` state accessors, `kstat_incr_irqs_this_cpu()`, PM hook stubs, generic-chip declarations, pending-affinity helpers, domain activation fallbacks, `struct irq_bit_descr`, and debugfs stubs.

## Control flow
Source files include this header to manipulate descriptor state consistently. Inline helpers centralize chip bus locking, descriptor lock acquisition/release, move-pending state, managed shutdown state, IRQ statistics increments, chained/NMI checks, and conditional feature stubs when configs are disabled.

## Dependencies
Depends on `linux/irqdesc.h`, kernel statistics, PM runtime, scheduler clock, and internal headers `debug.h` and `settings.h`.

## Integration points
Used by nearly every core IRQ implementation file in this work item. It is the private contract between descriptor management, chip flow handlers, IRQ request management, debugfs, migration, and PM code.

## Risks
The header explicitly warns against inclusion outside `kernel/irq`; exposing or relying on these internals would break encapsulation. State bits are low-level and easy to misuse if descriptor locks or chip bus locks are not held as required. Config-dependent stubs can hide feature absence from callers.

## Test/build signals
Build success across many Kconfig combinations validates stub coverage. Runtime signals are indirect: correct descriptor locking, IRQ state transitions, migration behavior, debugfs output, and statistics updates.
