# Research: sources/linux/include/asm-generic/bitops/non-atomic.h

## Purpose
Binds generic non-atomic bit helpers to the `arch_*` names when an architecture has no override, then exposes the non-instrumented aliases.

## Important APIs/Data Structures
- Macros and aliases: `_ASM_GENERIC_BITOPS_NON_ATOMIC_H_`, `arch___set_bit`, `arch___clear_bit`, `arch___change_bit`, `arch___test_and_set_bit`, `arch___test_and_clear_bit`, `arch___test_and_change_bit`, `arch_test_bit`, `arch_test_bit_acquire`.

## Control Flow
There is no runtime dispatch in this header; control flow is selected by preprocessor guards, configuration symbols, and architecture overrides during compilation. Ordering-sensitive paths rely on barrier or atomic primitives rather than ordinary C sequencing.

## Dependencies
- Includes: `<asm-generic/bitops/generic-non-atomic.h>`, `<asm-generic/bitops/non-instrumented-non-atomic.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It sits in the generic bit-operations layer and is normally reached through `<linux/bitops.h>` or an architecture `<asm/bitops.h>` wrapper. Integration is mainly through macro aliases consumed by generic kernel headers. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Runtime confidence comes from lock/atomic, futex, scheduler, and sanitizer stress tests that exercise SMP and instrumentation-sensitive paths.
