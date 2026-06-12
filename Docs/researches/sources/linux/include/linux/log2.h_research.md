# Research: sources/linux/include/linux/log2.h

## Purpose
Provides constant-capable and runtime integer base-2 helpers used for sizing, alignment, bit widths, and power-of-two calculations.

## Important APIs/Data Structures
Exports `__ilog2_u32`, `__ilog2_u64`, `is_power_of_2`, `__roundup_pow_of_two`, `__rounddown_pow_of_two`, `const_ilog2`, `ilog2`, `roundup_pow_of_two`, `rounddown_pow_of_two`, `order_base_2`, `bits_per`, and `max_pow_of_two_factor`.

## Control Flow
Macros use `__builtin_constant_p` to produce compile-time expressions when possible and inline functions otherwise. Runtime log helpers defer to `fls`, `fls64`, or architecture overrides.

## Dependencies
Includes `linux/types.h` and `linux/bitops.h`. Architectures may define `CONFIG_ARCH_HAS_ILOG2_U32` or `CONFIG_ARCH_HAS_ILOG2_U64`.

## Integration Points
Used by allocators, bitmaps, hash tables, compile-time array sizing, and any code that needs order or power-of-two rounding.

## Risks
`roundup_pow_of_two` and `rounddown_pow_of_two` are undefined for zero. Constant and runtime paths should agree; changes to compiler builtins or bitops can affect edge cases. `const_ilog2` returns 0 for values below 2.

## Test/Build Signals
Compile-time initialization tests should exercise constant expressions. Runtime tests should cover zero, one, powers of two, non-powers, 32-bit and 64-bit values, and architecture override builds.
