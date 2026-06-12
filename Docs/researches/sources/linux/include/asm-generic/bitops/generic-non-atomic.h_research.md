# Research: sources/linux/include/asm-generic/bitops/generic-non-atomic.h

## Purpose
Implements the raw, non-atomic bitmap operations shared by architecture fallbacks. The helpers compute the target word and mask, mutate plain memory, and use `READ_ONCE()` only for test-style loads.

## Important APIs/Data Structures
- Inline functions: `set_bit`, `generic___clear_bit`, `change_bit`, `generic___test_and_set_bit`, `generic___test_and_clear_bit`, `generic___test_and_change_bit`, `generic_test_bit`, `generic_test_bit_acquire`.
- Macros and aliases: `const___set_bit`, `const___clear_bit`, `const___change_bit`, `const___test_and_set_bit`, `const___test_and_clear_bit`, `const___test_and_change_bit`, `const_test_bit_acquire`.

## Control Flow
Callers enter through the inline helpers (`set_bit()`, `generic___clear_bit()`, `change_bit()`, `generic___test_and_set_bit()`, `generic___test_and_clear_bit()`, `generic___test_and_change_bit()`, `generic_test_bit()`, `generic_test_bit_acquire()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Architecture-provided symbols can short-circuit defaults through guards such as `_LINUX_BITOPS_H`. Ordering-sensitive paths rely on barrier or atomic primitives rather than ordinary C sequencing.

## Dependencies
- Includes: `<linux/bits.h>`, `<asm/barrier.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It sits in the generic bit-operations layer and is normally reached through `<linux/bitops.h>` or an architecture `<asm/bitops.h>` wrapper. Integration is mainly through macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Runtime confidence comes from lock/atomic, futex, scheduler, and sanitizer stress tests that exercise SMP and instrumentation-sensitive paths.
