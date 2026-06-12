# Research: sources/linux/include/asm-generic/cmpxchg-local.h

## Purpose
Implements a local, interrupt-protected compare/exchange fallback for small scalar sizes on architectures lacking specialized local cmpxchg.

## Important APIs/Data Structures
- Inline functions: `__cmpxchg_local`, `__generic_cmpxchg64_local`.
- Data declarations: 1 extern declaration(s).

## Control Flow
Callers enter through the inline helpers (`__cmpxchg_local()`, `__generic_cmpxchg64_local()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time.

## Dependencies
- Includes: `<linux/types.h>`, `<linux/irqflags.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It is part of the low-level concurrency substrate and relies on exact memory-ordering semantics. Integration is mainly through external definitions supplied by architecture or core kernel object files, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Runtime confidence comes from lock/atomic, futex, scheduler, and sanitizer stress tests that exercise SMP and instrumentation-sensitive paths.
