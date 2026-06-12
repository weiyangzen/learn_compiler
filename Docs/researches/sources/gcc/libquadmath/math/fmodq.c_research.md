# Research: sources/gcc/libquadmath/math/fmodq.c

## Purpose
Implements `fmodq`, returning the exact quad-precision remainder of `x / y` with truncation toward zero semantics.

## Important APIs/Data Structures
- `__float128 fmodq(__float128 x, __float128 y)`: exported remainder function.
- Bitfield macros `GET_FLT128_WORDS64`, `SET_FLT128_WORDS64`, `GET_FLT128_MSW64`.
- Internal normalized high/low word pairs `(hx, lx)` and `(hy, ly)` represent the significands during shift/subtract reduction.

## Control Flow
- Rejects exceptional inputs first: zero divisor, non-finite `x`, or NaN `y` return `(x * y) / (x * y)`.
- Returns early when `|x| < |y|` or exact signed zero when `|x| == |y|`.
- Computes binary exponents `ix` and `iy`, explicitly handling subnormals by counting leading bits.
- Normalizes both significands to integer-like fixed-point form, performs repeated subtract-and-shift reduction, then renormalizes the residue back into `__float128`.

## Dependencies
- Uses only `quadmath-imp.h` macros and constants from the local quadmath support layer.
- No cross-file function calls beyond the compiler/runtime arithmetic operators.

## Integration Points
- Serves as a building block for `remainderq` and `remquoq`, which first shrink their arguments with `fmodq`.
- Must preserve signed zero and exactness expectations relied on by higher-level remainder operations.

## Risks
- The manual normalization logic is sensitive to off-by-one errors in subnormal handling and exponent restoration.
- Exception generation for subnormal outputs depends on the final `x *= one` signal path remaining intact.

## Test/Build Signals
- The source comment documents a shift-and-subtract method; tests should emphasize subnormals, exact equality, huge exponent gaps, and exceptional inputs.
- No local test harness exists, but the implementation clearly aims for exact arithmetic rather than approximation.
