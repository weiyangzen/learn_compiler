# Research: sources/gcc/libquadmath/math/ilogbq.c

## Purpose
Implements `ilogbq`, returning the unbiased base-2 exponent of a quad value as an integer, with C99-defined special-case results.

## Important APIs/Data Structures
- `int ilogbq(__float128 x)`: exported exponent extractor.
- `GET_FLT128_WORDS64`: raw access to exponent and payload bits.
- Uses `FP_ILOGB0`, `FP_ILOGBNAN`, `INT_MAX`, `errno`, and `feraiseexcept(FE_INVALID)`.

## Control Flow
- Masks off the sign bit and checks for zero/subnormal values first.
- Zero returns `FP_ILOGB0` after setting `errno = EDOM` and raising `FE_INVALID`.
- Subnormals are normalized by repeated left shifting to count the effective exponent.
- Normal finite values return the stored exponent minus the quad bias.
- Infinities and NaNs follow the configured `FP_ILOGBNAN` / `INT_MAX` conventions, again raising `FE_INVALID` and setting `errno`.

## Dependencies
- Includes `<math.h>` and `quadmath-imp.h`.
- Depends on platform floating-point exception support.

## Integration Points
- Supports code paths that need integer exponents rather than floating-point `logbq`.
- Must stay aligned with the project's `logbq` and bit-layout conventions.

## Risks
- This function intentionally raises invalid on zero and NaN-like cases; replacing it with a simpler exponent decode would change observable behavior.
- Subnormal loops are straightforward but easy to off-by-one.

## Test/Build Signals
- The comment block documents the expected zero/NaN/Inf return values.
- Tests should cover zero, NaNs, infinities, normals, and both high-word and low-word subnormal cases.
