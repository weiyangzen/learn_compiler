# Research: sources/linux/include/asm-generic/bitops/non-instrumented-non-atomic.h

## Purpose
Defines internal non-instrumented aliases for non-atomic bit operations so instrumentation layers can wrap or bypass them deliberately.

## Important APIs/Data Structures
- Macros and aliases: `___set_bit`, `___clear_bit`, `___change_bit`, `___test_and_set_bit`, `___test_and_clear_bit`, `___test_and_change_bit`, `_test_bit`, `_test_bit_acquire`.

## Control Flow
There is no runtime dispatch in this header; control flow is selected by preprocessor guards, configuration symbols, and architecture overrides during compilation.

## Dependencies
- Includes: None visible in this header.
- Configuration symbols: None visible in this header.

## Integration Points
It sits in the generic bit-operations layer and is normally reached through `<linux/bitops.h>` or an architecture `<asm/bitops.h>` wrapper. Integration is mainly through macro aliases consumed by generic kernel headers. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Runtime confidence comes from lock/atomic, futex, scheduler, and sanitizer stress tests that exercise SMP and instrumentation-sensitive paths.
