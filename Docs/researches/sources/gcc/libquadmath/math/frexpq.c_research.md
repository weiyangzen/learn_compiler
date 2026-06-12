# Research: sources/gcc/libquadmath/math/frexpq.c

## Purpose
Implements `frexpq`, decomposing a quad value into a normalized fraction in `[0.5, 1)` and an integer exponent.

## Important APIs/Data Structures
- `__float128 frexpq(__float128 x, int *eptr)`: exported decomposition routine.
- `GET_FLT128_WORDS64`, `SET_FLT128_MSW64`, `GET_FLT128_MSW64`: raw exponent/significand access.
- Constant `two114`: scaling factor used to normalize subnormals temporarily.

## Control Flow
- Initializes `*eptr` to zero.
- Returns `x + x` unchanged for zero, infinity, and NaN, matching the file comment's special-case contract while preserving signaling behavior.
- Scales subnormal inputs by `2^114`, then compensates the output exponent by `-114`.
- Extracts the unbiased exponent, rewrites the stored exponent field to `0x3ffe`, and returns the normalized fraction.

## Dependencies
- Includes only `quadmath-imp.h`.

## Integration Points
- Used by logarithm implementations such as `logq`, `log1pq`, `log2q`, and `log10q` to perform stable exponent/mantissa reduction.
- Provides denormal-safe decomposition that other functions assume.

## Risks
- The special-case return uses `x + x` instead of plain `x`, so edits that remove it can change NaN signaling.
- Incorrect exponent rebiasing would destabilize every caller that depends on exact mantissa normalization.

## Test/Build Signals
- Comments define the semantic contract precisely; tests should cover zero, infinities, NaNs, subnormals, and representative normal values.
- There is no local self-test, but multiple other math files depend directly on this routine.
