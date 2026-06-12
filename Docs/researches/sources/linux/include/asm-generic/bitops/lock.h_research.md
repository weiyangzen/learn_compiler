# Research: sources/linux/include/asm-generic/bitops/lock.h

## Purpose
Provides generic architecture lock bit operations with acquire/release ordering around atomic bit operations and barrier primitives.

## Important APIs/Data Structures
- Inline functions: `arch_test_and_set_bit_lock`, `arch_clear_bit_unlock`, `clear_bit_unlock`, `arch_xor_unlock_is_negative_byte`.
- Macros and aliases: `_ASM_GENERIC_BITOPS_LOCK_H_`.

## Control Flow
Callers enter through the inline helpers (`arch_test_and_set_bit_lock()`, `arch_clear_bit_unlock()`, `clear_bit_unlock()`, `arch_xor_unlock_is_negative_byte()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Architecture-provided symbols can short-circuit defaults through guards such as `arch_xor_unlock_is_negative_byte`. Ordering-sensitive paths rely on barrier or atomic primitives rather than ordinary C sequencing.

## Dependencies
- Includes: `<linux/atomic.h>`, `<linux/compiler.h>`, `<asm/barrier.h>`, `<asm-generic/bitops/instrumented-lock.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It sits in the generic bit-operations layer and is normally reached through `<linux/bitops.h>` or an architecture `<asm/bitops.h>` wrapper. Integration is mainly through macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Runtime confidence comes from lock/atomic, futex, scheduler, and sanitizer stress tests that exercise SMP and instrumentation-sensitive paths.
