# Research: sources/linux/arch/parisc/include/asm/irqflags.h

## Purpose
Implements PARISC local interrupt enable/disable/save/restore primitives.

## Important APIs/Data Structures
Defined inline/local routines: `arch_local_save_flags`, `arch_local_irq_disable`, `arch_local_irq_enable`, `arch_local_irq_save`, `arch_local_irq_restore`, `arch_irqs_disabled_flags`, `arch_irqs_disabled`.

## Control Flow
Inline assembly updates the processor status word, and generic spinlock/irqsave code builds on these primitives.

## Dependencies
Direct include dependencies: `linux/types.h`, `asm/psw.h`. Behavior/layout depends on config guards such as `CONFIG_LIGHTWEIGHT_SPINLOCK_CHECK`.

## Integration Points
Core dependency for locking, interrupt entry/exit, and any path using `local_irq_*` helpers.

## Risks
Ordering or PSW mistakes create races that are difficult to reproduce and can break the entire locking model.

## Test/Build Signals
Signals are broad system stability under interrupts and successful lockdep/irqsave-heavy code paths.
