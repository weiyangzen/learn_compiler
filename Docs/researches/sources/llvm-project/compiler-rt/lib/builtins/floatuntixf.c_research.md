# Research: sources/llvm-project/compiler-rt/lib/builtins/floatuntixf.c

## Purpose
Implements `__floatuntixf`, converting a unsigned 128-bit integer to extended precision floating-point.

## Important APIs/Data Structures
Exports `__floatuntixf` and, for some ARM EABI single/double conversions, aliases such as `__aeabi_*`. Template-based variants define `SRC_*` and `DST_*` macros before including `int_to_fp_impl.inc`; hand-written quad/extended variants construct the destination representation directly.

## Control Flow
The conversion handles zero specially, determines the source magnitude, finds the leading set bit, positions the significand for the destination precision, applies round-to-nearest-even when low bits are discarded, sets the biased exponent, and applies the sign for signed inputs.

## Dependencies
Depends on `int_lib.h`, `fp_lib.h`, and/or `int_to_fp_impl.inc` as included by the file. Extended-format variants use explicit x87 representation constants.

## Integration Points
Used by compiler-generated integer-to-floating casts for targets that need runtime conversion helpers or libgcc-compatible ABI symbols.

## Risks
Rounding at precision boundaries is the key risk, especially for large integers just above the exact range of the destination. Signed minimum values must be converted without overflowing when negated.

## Test/Build Signals
Build signal is export of `__floatuntixf` and aliases where configured. Runtime tests should include zero, one, minus one for signed variants, powers of two, largest exact integer, values requiring rounding, and maximum-width inputs.
