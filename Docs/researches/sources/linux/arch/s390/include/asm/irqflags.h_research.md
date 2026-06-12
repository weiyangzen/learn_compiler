# Research: sources/linux/arch/s390/include/asm/irqflags.h

## Purpose
Implements low-level interrupt enable/disable/save/restore primitives for s390 by manipulating the hardware system mask.

## Important APIs/data structures
Key primitives are `arch_local_save_flags()`, `arch_local_irq_save()`, `arch_local_irq_disable()`, `arch_local_irq_enable_external()`, `arch_local_irq_enable()`, `arch_local_irq_restore()`, `arch_irqs_disabled_flags()`, and `arch_irqs_disabled()`. Low-level helpers `__arch_local_irq_stosm`, `__arch_local_irq_stnsm`, and `__arch_local_irq_ssm` wrap the actual instructions.

## Control flow
The save/disable path uses `stnsm` to atomically store prior flags and clear interrupt-enable bits; enable paths use `stosm`; restore only transitions from disabled back to enabled and intentionally does not replay arbitrary historical mask state. Under `CONFIG_KMSAN`, the functions become `noinline notrace` to avoid sanitizer recursion issues.

## Dependencies
Depends on `linux/types.h` and KMSAN config state. The semantics are tied directly to s390 system-mask encoding.

## Integration points
Used pervasively by spinlocks, interrupt entry/exit, scheduler-critical sections, MMU context switching, and any arch code needing local IRQ control.

## Risks
This code is foundational. Misprogramming the mask bits or restore semantics would cause deadlocks, interrupt storms, or silent loss of interruptibility. The limited restore behavior is intentional, so callers must not assume full mask replay.

## Test/build signals
Signals are broad system stability under interrupt-heavy workloads and lock-debug scenarios. There is no narrow unit test; failures usually surface as global scheduling or interrupt breakage.
