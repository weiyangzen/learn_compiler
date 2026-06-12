# Research: sources/linux/include/asm-generic/softirq_stack.h

## Purpose
Provides a generic softirq-on-own-stack hook, defaulting to the normal softirq path.

## Important APIs/Data Structures
- Inline functions: `do_softirq_own_stack`.

## Control Flow
Callers enter through the inline helpers (`do_softirq_own_stack()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Configuration branches visible here include `CONFIG_SOFTIRQ_ON_OWN_STACK`.

## Dependencies
- Includes: None visible in this header.
- Configuration symbols: `CONFIG_SOFTIRQ_ON_OWN_STACK`.

## Integration Points
It connects architecture interrupt state with generic IRQ accounting and entry code. Integration is mainly through inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_SOFTIRQ_ON_OWN_STACK`.
