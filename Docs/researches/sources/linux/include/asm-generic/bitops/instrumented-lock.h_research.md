# Research: sources/linux/include/asm-generic/bitops/instrumented-lock.h

## Purpose
Wraps lock-oriented bit operations with instrumentation while preserving acquire/release locking semantics supplied by architecture bitops.

## Important APIs/Data Structures
- Inline functions: `prefix`, `__clear_bit_unlock`, `test_and_set_bit_lock`, `xor_unlock_is_negative_byte`.

## Control Flow
Callers enter through the inline helpers (`prefix()`, `__clear_bit_unlock()`, `test_and_set_bit_lock()`, `xor_unlock_is_negative_byte()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Ordering-sensitive paths rely on barrier or atomic primitives rather than ordinary C sequencing.

## Dependencies
- Includes: `<linux/instrumented.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It sits in the generic bit-operations layer and is normally reached through `<linux/bitops.h>` or an architecture `<asm/bitops.h>` wrapper. Integration is mainly through inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Runtime confidence comes from lock/atomic, futex, scheduler, and sanitizer stress tests that exercise SMP and instrumentation-sensitive paths.
