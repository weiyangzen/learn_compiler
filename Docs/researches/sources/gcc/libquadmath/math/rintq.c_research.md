# Research: sources/gcc/libquadmath/math/rintq.c

## Purpose
Rounds a quad value to an integral value according to the current rounding mode, allowing inexact exceptions as `rint` requires.

## Important APIs/Data Structures
- `__float128 rintq(__float128 x)`: exported rounding routine.
- `TWO112[2]`: large constants for the add/subtract rounding trick.
- `GET_FLT128_WORDS64` and `SET_FLT128_MSW64`.

## Control Flow
- Extracts sign and unbiased exponent.
- For `|x| < 1`, adds and subtracts the sign-matched `TWO112` constant, then restores the sign bit of the rounded zero-or-one result.
- For `0 <= exponent < 112`, performs the same add/subtract trick directly.
- For already integral values it returns `x`, and for infinities/NaNs it returns `x + x`.

## Dependencies
- Includes `quadmath-imp.h`.
- Uses `NO_MATH_REDIRECT` to avoid redirection issues during compilation.

## Integration Points
- Baseline current-mode rounding primitive that differs from `nearbyintq` mainly in exception behavior.
- Supports callers that want a rounded quad result rather than integer conversion.

## Risks
- The add/subtract trick assumes default quad evaluation rather than extended intermediates; the file guards this with local coding style and macros.
- Signed-zero restoration for tiny magnitudes is intentional.

## Test/Build Signals
- The source comment documents the method and notes that inexact is raised when appropriate.
- Tests should compare with `nearbyintq` under different rounding modes and verify NaN/Inf behavior.
