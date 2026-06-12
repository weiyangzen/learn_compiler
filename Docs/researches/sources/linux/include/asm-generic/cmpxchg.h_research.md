# Research: sources/linux/include/asm-generic/cmpxchg.h

## Purpose
Provides generic compare/exchange and exchange fallback macros, including compile-time size dispatch and invalid-size diagnostics.

## Important APIs/Data Structures
- Inline functions: `__generic_xchg`.
- Macros and aliases: `generic_xchg(ptr, x)`, `generic_cmpxchg_local(ptr, o, n)`, `generic_cmpxchg64_local(ptr, o, n)`, `arch_xchg`, `arch_cmpxchg_local`, `arch_cmpxchg64_local`, `arch_cmpxchg`, `arch_cmpxchg64`.
- Data declarations: 1 extern declaration(s).

## Control Flow
Callers enter through the inline helpers (`__generic_xchg()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Configuration branches visible here include `CONFIG_64BIT`, `CONFIG_SMP`. Architecture-provided symbols can short-circuit defaults through guards such as `arch_cmpxchg64_local`, `arch_cmpxchg_local`, `arch_xchg`.

## Dependencies
- Includes: `<linux/types.h>`, `<linux/irqflags.h>`, `<asm-generic/cmpxchg-local.h>`.
- Configuration symbols: `CONFIG_64BIT`, `CONFIG_SMP`.

## Integration Points
It is an asm-generic fallback header consumed by architecture headers that either include it directly or override selected symbols before inclusion. Integration is mainly through external definitions supplied by architecture or core kernel object files, macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_64BIT`, `CONFIG_SMP`.
