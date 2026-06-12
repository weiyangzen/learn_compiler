# Research: sources/gcc/libquadmath/math/ceilq.c

## Purpose
Implements quad-precision `ceilq` by directly manipulating the IEEE-128 significand and exponent fields.

## Important APIs/Data Structures
- Public API: `__float128 ceilq(__float128 x)`.
- Bit helpers: `GET_FLT128_WORDS64`, `SET_FLT128_WORDS64`.
- Internal working fields: high/low 64-bit words and exponent-derived `j0`.

## Control Flow
The function decodes the unbiased exponent `j0` and splits behavior into three ranges: magnitudes below 1, mid-range values with fractional bits in the high or low word, and values large enough to already be integral or special. For positive fractional inputs it increments the integer field before masking off fractional bits; for negative inputs it truncates toward positive infinity by clearing fractional bits without adding except where carries must propagate through the low word.

## Dependencies
Depends only on `quadmath-imp.h` bit macros and the assumed IEEE-128 layout.

## Integration Points
This is a standalone rounding primitive that other math code may rely on indirectly. Its behavior must match C/POSIX expectations for signed zero, NaN, and infinities.

## Risks
The implementation is representation-specific and easy to misread because the comments mention rounding toward `-inf` even though the function is `ceilq`. Off-by-one errors in carry propagation or masking would immediately break exact rounding at integer boundaries.

## Test/Build Signals
No embedded tests. Build success is just successful compilation of the bit-twiddling macros; runtime signals are implicit in returned values for NaN/Inf and preservation of signed zero behavior.
