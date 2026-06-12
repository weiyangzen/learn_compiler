# Research: sources/linux/include/asm-generic/hardirq.h

## Purpose
Defines generic hard-IRQ per-CPU accounting state and the default bad-IRQ acknowledgement hook.

## Important APIs/Data Structures
- Inline functions: `ack_bad_irq`.
- Data declarations: 1 typedef declaration(s).

## Control Flow
Callers enter through the inline helpers (`ack_bad_irq()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Architecture-provided symbols can short-circuit defaults through guards such as `ack_bad_irq`.

## Dependencies
- Includes: `<linux/cache.h>`, `<linux/threads.h>`, `<linux/irq.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It connects architecture interrupt state with generic IRQ accounting and entry code. Integration is mainly through inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.
- MM and page-table fallbacks are highly configuration-sensitive; an apparently no-op helper may be correct only for cache-coherent or folded-page-table architectures.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
