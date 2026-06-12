# Research: sources/linux/include/asm-generic/bitops/le.h

## Purpose
Provides little-endian bitmap bit operations by swizzling bit numbers on big-endian machines and delegating to regular bitops.

## Important APIs/Data Structures
- Inline functions: `defined`, `set_bit_le`, `clear_bit_le`, `__set_bit_le`, `__clear_bit_le`, `test_and_set_bit_le`, `test_and_clear_bit_le`, `__test_and_set_bit_le`, `__test_and_clear_bit_le`.
- Macros and aliases: `_ASM_GENERIC_BITOPS_LE_H_`, `BITOP_LE_SWIZZLE`, `BITOP_LE_SWIZZLE`.

## Control Flow
Callers enter through the inline helpers (`defined()`, `set_bit_le()`, `clear_bit_le()`, `__set_bit_le()`, `__clear_bit_le()`, `test_and_set_bit_le()`, `test_and_clear_bit_le()`, `__test_and_set_bit_le()`...); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time.

## Dependencies
- Includes: `<asm/types.h>`, `<asm/byteorder.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It sits in the generic bit-operations layer and is normally reached through `<linux/bitops.h>` or an architecture `<asm/bitops.h>` wrapper. Integration is mainly through macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- The main risk is treating this fallback as universally correct: many asm-generic headers are defaults that an architecture may need to override for correctness or performance.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Runtime confidence comes from lock/atomic, futex, scheduler, and sanitizer stress tests that exercise SMP and instrumentation-sensitive paths.
