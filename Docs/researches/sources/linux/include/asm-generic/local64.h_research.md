# Research: sources/linux/include/asm-generic/local64.h

## Purpose
Defines local 64-bit atomic operations, mapping to `atomic64_t` when available and to `local_t` on 64-bit atomic-long systems.

## Important APIs/Data Structures
- Inline functions: `LOCAL64_INIT`, `local64_read`, `local64_try_cmpxchg`.
- Macros and aliases: `LOCAL64_INIT(i)`, `local64_read(l)`, `local64_set(l,i)`, `local64_inc(l)`, `local64_dec(l)`, `local64_add(i,l)`, `local64_sub(i,l)`, `local64_sub_and_test(i, l)`, `local64_dec_and_test(l)`, `local64_inc_and_test(l)`, `local64_add_negative(i, l)`, `local64_add_return(i, l)`, `local64_sub_return(i, l)`, `local64_inc_return(l)`, `local64_xchg(l, n)`, `local64_add_unless(l, _a, u)`, `local64_inc_not_zero(l)`, `__local64_inc(l)`, and 26 more.
- Data declarations: 2 typedef declaration(s).

## Control Flow
Callers enter through the inline helpers (`LOCAL64_INIT()`, `local64_read()`, `local64_try_cmpxchg()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Ordering-sensitive paths rely on barrier or atomic primitives rather than ordinary C sequencing.

## Dependencies
- Includes: `<linux/percpu.h>`, `<asm/types.h>`, `<asm/local.h>`, `<linux/atomic.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It is part of the low-level concurrency substrate and relies on exact memory-ordering semantics. Integration is mainly through macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.
- Many symbols are macro-selected, so include order and architecture override timing can silently change semantics without producing local compile errors.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Runtime confidence comes from lock/atomic, futex, scheduler, and sanitizer stress tests that exercise SMP and instrumentation-sensitive paths.
