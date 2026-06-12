# Research: sources/gcc/libquadmath/math/floorq.c

## Purpose
Implements quad-precision `floorq` by manipulating exponent and significand bits directly.

## Important APIs/Data Structures
- Public API: `__float128 floorq(__float128 x)`.
- Bit helpers: `GET_FLT128_WORDS64`, `SET_FLT128_WORDS64`.
- Internal fields: high/low 64-bit words, exponent-derived `j0`, masks and carry variable `j`.

## Control Flow
The function decodes the unbiased exponent and separates behavior into sub-unit magnitudes, mid-range values with fractional bits, and already-integral or special large values. For negative fractional inputs it increments before masking to round toward negative infinity; for positive inputs it simply truncates fractional bits. The low-word path includes carry handling when the fractional boundary falls below bit 48.

## Dependencies
Depends on `quadmath-imp.h` and the precise IEEE-128 representation.

## Integration Points
This is a core rounding primitive and is also used by `expm1q` for exponent reduction. Correct signed-zero and integer-boundary handling are important for higher-level functions.

## Risks
Like `ceilq`, this code is vulnerable to off-by-one and carry bugs because it encodes rounding semantics in bit arithmetic. Portability is limited to the expected quad representation.

## Test/Build Signals
No embedded tests. Build success is mainly compilation of the bit macros; runtime correctness is observable through callers such as `expm1q`.
