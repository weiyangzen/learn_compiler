# Research: sources/linux/include/asm-generic/bitops/instrumented-non-atomic.h

## Purpose
Wraps non-atomic bit operations with KASAN/KCSAN-style instrumentation and exposes the public non-atomic bitop names.

## Important APIs/Data Structures
- Inline functions: `prefix`, `clear_bit`, `change_bit`, `__instrument_read_write_bitop`, `___test_and_set_bit`, `___test_and_clear_bit`, `___test_and_change_bit`, `_test_bit`, `_test_bit_acquire`.

## Control Flow
Callers enter through the inline helpers (`prefix()`, `clear_bit()`, `change_bit()`, `__instrument_read_write_bitop()`, `___test_and_set_bit()`, `___test_and_clear_bit()`, `___test_and_change_bit()`, `_test_bit()`...); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Configuration branches visible here include `CONFIG_KCSAN_ASSUME_PLAIN_WRITES_ATOMIC`. Ordering-sensitive paths rely on barrier or atomic primitives rather than ordinary C sequencing.

## Dependencies
- Includes: `<linux/instrumented.h>`.
- Configuration symbols: `CONFIG_KCSAN_ASSUME_PLAIN_WRITES_ATOMIC`.

## Integration Points
It sits in the generic bit-operations layer and is normally reached through `<linux/bitops.h>` or an architecture `<asm/bitops.h>` wrapper. Integration is mainly through inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_KCSAN_ASSUME_PLAIN_WRITES_ATOMIC`.
- Runtime confidence comes from lock/atomic, futex, scheduler, and sanitizer stress tests that exercise SMP and instrumentation-sensitive paths.
