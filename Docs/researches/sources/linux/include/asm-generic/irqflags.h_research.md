# Research: sources/linux/include/asm-generic/irqflags.h

## Purpose
Defines generic local IRQ save/restore/enable/disable helpers when the architecture has simple flag semantics.

## Important APIs/Data Structures
- Inline functions: `arch_local_irq_save`, `arch_irqs_disabled_flags`, `arch_local_irq_enable`, `arch_local_irq_disable`, `arch_irqs_disabled`.
- Macros and aliases: `ARCH_IRQ_DISABLED`, `ARCH_IRQ_ENABLED`.

## Control Flow
Callers enter through the inline helpers (`arch_local_irq_save()`, `arch_irqs_disabled_flags()`, `arch_local_irq_enable()`, `arch_local_irq_disable()`, `arch_irqs_disabled()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Architecture-provided symbols can short-circuit defaults through guards such as `ARCH_IRQ_DISABLED`, `arch_irqs_disabled`, `arch_irqs_disabled_flags`, `arch_local_irq_disable`, `arch_local_irq_enable`, `arch_local_irq_restore`, `arch_local_irq_save`, `arch_local_save_flags`.

## Dependencies
- Includes: None visible in this header.
- Configuration symbols: None visible in this header.

## Integration Points
It connects architecture interrupt state with generic IRQ accounting and entry code. Integration is mainly through macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
