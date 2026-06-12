# Research: sources/linux/include/asm-generic/irq_work.h

## Purpose
Provides a generic IRQ-work include point and default architecture hooks.

## Important APIs/Data Structures
- Inline functions: `arch_irq_work_has_interrupt`.

## Control Flow
Callers enter through the inline helpers (`arch_irq_work_has_interrupt()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time.

## Dependencies
- Includes: None visible in this header.
- Configuration symbols: None visible in this header.

## Integration Points
It connects architecture interrupt state with generic IRQ accounting and entry code. Integration is mainly through inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
