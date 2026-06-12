# Research: sources/linux/include/asm-generic/local.h

## Purpose
Defines local atomic operations backed by `atomic_long_t` for per-CPU or CPU-local counters.

## Important APIs/Data Structures
- Inline functions: `LOCAL_INIT`.
- Macros and aliases: `LOCAL_INIT(i)`, `local_read(l)`, `local_set(l,i)`, `local_inc(l)`, `local_dec(l)`, `local_add(i,l)`, `local_sub(i,l)`, `local_sub_and_test(i, l)`, `local_dec_and_test(l)`, `local_inc_and_test(l)`, `local_add_negative(i, l)`, `local_add_return(i, l)`, `local_sub_return(i, l)`, `local_inc_return(l)`, `local_cmpxchg(l, o, n)`, `local_try_cmpxchg(l, po, n)`, `local_xchg(l, n)`, `local_add_unless(l, _a, u)`, and 5 more.
- Data declarations: 1 typedef declaration(s).

## Control Flow
Callers enter through the inline helpers (`LOCAL_INIT()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Ordering-sensitive paths rely on barrier or atomic primitives rather than ordinary C sequencing.

## Dependencies
- Includes: `<linux/percpu.h>`, `<linux/atomic.h>`, `<asm/types.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It is part of the low-level concurrency substrate and relies on exact memory-ordering semantics. Integration is mainly through macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.
- Many symbols are macro-selected, so include order and architecture override timing can silently change semantics without producing local compile errors.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Runtime confidence comes from lock/atomic, futex, scheduler, and sanitizer stress tests that exercise SMP and instrumentation-sensitive paths.
