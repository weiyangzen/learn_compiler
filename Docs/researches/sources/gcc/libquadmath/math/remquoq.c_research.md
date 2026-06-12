# Research: sources/gcc/libquadmath/math/remquoq.c

## Purpose
Computes both the IEEE-style remainder and a low-bit approximation of the quotient for quad inputs.

## Important APIs/Data Structures
- `__float128 remquoq(__float128 x, __float128 y, int *quo)`: exported routine.
- `fmodq` for coarse reduction.
- `GET_FLT128_WORDS64` plus sign variables `sx` and `qs`.

## Control Flow
- Rejects zero divisors, non-finite dividends, and NaN divisors via `(x * y) / (x * y)`.
- Optionally reduces `x` with `fmodq(x, 8 * y)` so the remaining quotient information fits in a few low bits.
- Handles exact equality as zero remainder with quotient `±1`.
- Works with absolute values and subtracts `4y`, `2y`, and then `y` one or two more times to build `cquo`.
- Applies the quotient sign, ensures zero remainder has the correct sign even in round-downward mode, then restores the original sign to the remainder.

## Dependencies
- Includes `quadmath-imp.h`.
- Calls `fmodq` and `fabsq`.

## Integration Points
- Closely related to `remainderq`, but additionally exposes quotient information required by functions such as argument reduction helpers.
- Depends on `fmodq` providing a stable exact coarse reduction.

## Risks
- The quotient returned is intentionally only congruent to the true quotient modulo a small range; callers must understand that contract.
- The signed-zero correction at the end is easy to overlook but affects conformance.

## Test/Build Signals
- The file comment and structure show that the quotient is accumulated in low bits (`1`, `2`, `4`).
- Tests should cover quotient sign, half-way tie behavior, exact zero remainder, and exceptional inputs.
