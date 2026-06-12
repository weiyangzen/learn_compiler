# Research: sources/linux/include/asm-generic/rwonce.h

## Purpose
Defines `READ_ONCE()` and `WRITE_ONCE()` primitives with compiler, KASAN, and KCSAN integration.

## Important APIs/Data Structures
- Inline functions: `__read_once_word_nocheck`, `read_word_at_a_time`.
- Macros and aliases: `compiletime_assert_rwonce_type(t)`, `__READ_ONCE(x)`, `READ_ONCE(x)`, `__WRITE_ONCE(x, val)`, `WRITE_ONCE(x, val)`, `READ_ONCE_NOCHECK(x)`.

## Control Flow
Callers enter through the inline helpers (`__read_once_word_nocheck()`, `read_word_at_a_time()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Ordering-sensitive paths rely on barrier or atomic primitives rather than ordinary C sequencing.

## Dependencies
- Includes: `<linux/compiler_types.h>`, `<linux/kasan-checks.h>`, `<linux/kcsan-checks.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It is part of the low-level concurrency substrate and relies on exact memory-ordering semantics. Integration is mainly through macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.
- MM and page-table fallbacks are highly configuration-sensitive; an apparently no-op helper may be correct only for cache-coherent or folded-page-table architectures.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Runtime confidence comes from lock/atomic, futex, scheduler, and sanitizer stress tests that exercise SMP and instrumentation-sensitive paths.
