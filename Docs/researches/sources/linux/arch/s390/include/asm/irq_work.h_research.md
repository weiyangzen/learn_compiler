# Research: sources/linux/arch/s390/include/asm/irq_work.h

## Purpose
Supplies the s390 architecture answer to whether irq_work can raise an interrupt.

## Important APIs/data structures
The only API is `arch_irq_work_has_interrupt()`, which always returns `true`.

## Control flow
There is no branching beyond the constant return value. Generic irq_work code uses this hook to decide that the architecture can drive irq_work by interrupt rather than by polling alone.

## Dependencies
None beyond the generic irq_work include graph.

## Integration points
Consumed directly by the generic irq_work subsystem.

## Risks
Because the result is unconditional, the architecture is promising that an interrupt-backed irq_work path exists on all relevant configurations. If that assumption changes, generic irq_work behavior could become inefficient or incorrect.

## Test/build signals
Build coverage is trivial. Runtime signals come from irq_work users that expect prompt interrupt-driven execution.
