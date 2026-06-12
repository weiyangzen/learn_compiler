# Research: sources/linux/include/asm-generic/irq.h

## Purpose
Defines generic IRQ defaults such as `NR_IRQS` and canonicalization for architectures with simple IRQ numbering.

## Important APIs/Data Structures
- Inline functions: `irq_canonicalize`.
- Macros and aliases: `NR_IRQS`.

## Control Flow
Callers enter through the inline helpers (`irq_canonicalize()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Architecture-provided symbols can short-circuit defaults through guards such as `NR_IRQS`.

## Dependencies
- Includes: None visible in this header.
- Configuration symbols: None visible in this header.

## Integration Points
It connects architecture interrupt state with generic IRQ accounting and entry code. Integration is mainly through macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
