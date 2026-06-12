# Research: sources/linux/include/asm-generic/bitops/fls.h

## Purpose
Defines the generic 32-bit find-last-set helper used when an architecture does not provide `fls()`. It supplies a constant, inline bit-scan fallback for generic bit operations.

## Important APIs/Data Structures
- Inline functions: `last`.
- Macros and aliases: `_ASM_GENERIC_BITOPS_FLS_H_`, `fls(x)`.

## Control Flow
Callers enter through the inline helpers (`last()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time.

## Dependencies
- Includes: None visible in this header.
- Configuration symbols: None visible in this header.

## Integration Points
It sits in the generic bit-operations layer and is normally reached through `<linux/bitops.h>` or an architecture `<asm/bitops.h>` wrapper. Integration is mainly through macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- The main risk is treating this fallback as universally correct: many asm-generic headers are defaults that an architecture may need to override for correctness or performance.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Runtime confidence comes from lock/atomic, futex, scheduler, and sanitizer stress tests that exercise SMP and instrumentation-sensitive paths.
