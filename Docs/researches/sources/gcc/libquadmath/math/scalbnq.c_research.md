# Research: sources/gcc/libquadmath/math/scalbnq.c

## Purpose
Scales a quad value by `2^n` where `n` is an `int`, using direct exponent manipulation.

## Important APIs/Data Structures
- `__float128 scalbnq(__float128 x, int n)`: exported scaler.
- Constants `two114`, `twom114`, `huge`, and `tiny`.
- Bit helpers `GET_FLT128_WORDS64`, `GET_FLT128_MSW64`, `SET_FLT128_MSW64`.

## Control Flow
- Extracts the exponent and handles zeros and subnormals by temporarily multiplying subnormals by `2^114`.
- Returns `x + x` for NaNs and infinities.
- Forces obvious underflow or overflow with signed `tiny`/`huge` products for extreme `n`.
- Rewrites the stored exponent directly for normal results, or routes through a scaled subnormal path when the final exponent falls below the normal range.

## Dependencies
- Includes `quadmath-imp.h`.
- Calls `copysignq`.

## Integration Points
- Core exponent-scaling primitive used directly by `ldexpq` and by `powq` when it needs to produce subnormal outputs.
- Must stay consistent with `scalblnq` aside from the exponent type.

## Risks
- Magic thresholds such as `50000` and `114` encode representation knowledge and should not be treated casually.
- Correct signed underflow/overflow behavior depends on using the `copysignq` products instead of a plain constant return.

## Test/Build Signals
- The file comment documents the exponent-manipulation approach.
- Tests should cover normal results, overflow, underflow, subnormals, and alignment with `scalblnq` on overlapping exponent ranges.
