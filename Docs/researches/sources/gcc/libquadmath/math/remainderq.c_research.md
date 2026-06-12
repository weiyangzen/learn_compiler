# Research: sources/gcc/libquadmath/math/remainderq.c

## Purpose
Implements IEEE remainder for quad precision, returning `x - n*p` where `n` is the nearest integer to `x/p` with ties to even.

## Important APIs/Data Structures
- `__float128 remainderq(__float128 x, __float128 p)`: exported remainder routine.
- `fmodq` for initial range reduction.
- `GET_FLT128_WORDS64` and `SET_FLT128_MSW64` for sign management.

## Control Flow
- Rejects zero divisors, non-finite `x`, and NaN divisors via `(x * p) / (x * p)`.
- For moderate divisors, first reduces `x` with `fmodq(x, p + p)` so the remaining magnitude is below `2p`.
- Handles exact `|x| == |p|` as signed zero.
- Works on absolute values, then subtracts `p` once or twice depending on whether `x` exceeds `p/2`, with a separate branch for very small `p` where `0.5 * p` could underflow.
- Restores the original sign at the end by rewriting the sign bit.

## Dependencies
- Includes `quadmath-imp.h`.
- Calls `fmodq` and `fabsq`.

## Integration Points
- Builds on `fmodq` and complements `remquoq`, which performs a similar reduction while also returning quotient bits.
- Provides the IEEE tie-to-even remainder interface expected by libm users.

## Risks
- The small-divisor branch exists specifically to avoid underflow in `0.5 * p`; removing it would break edge cases.
- Tie handling depends on the exact comparison sequence after the initial `fmodq` reduction.

## Test/Build Signals
- The file comment describes the infinite-precision definition and ties-to-even rule.
- Tests should cover half-way quotients, tiny divisors, exact equal-magnitude cases, and exceptional inputs.
