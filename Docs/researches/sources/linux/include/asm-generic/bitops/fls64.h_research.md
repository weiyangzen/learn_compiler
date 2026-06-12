# Research: sources/linux/include/asm-generic/bitops/fls64.h

## Purpose
Defines the generic 64-bit find-last-set helper `fls64()`, selecting the cheap `fls()` path when `unsigned long` is 64 bits and splitting the value otherwise.

## Important APIs/Data Structures
- Inline functions: `last`, `fls64`.
- Macros and aliases: `_ASM_GENERIC_BITOPS_FLS64_H_`.

## Control Flow
Callers enter through the inline helpers (`last()`, `fls64()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time.

## Dependencies
- Includes: `<asm/types.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It sits in the generic bit-operations layer and is normally reached through `<linux/bitops.h>` or an architecture `<asm/bitops.h>` wrapper. Integration is mainly through macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- The main risk is treating this fallback as universally correct: many asm-generic headers are defaults that an architecture may need to override for correctness or performance.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Runtime confidence comes from lock/atomic, futex, scheduler, and sanitizer stress tests that exercise SMP and instrumentation-sensitive paths.
