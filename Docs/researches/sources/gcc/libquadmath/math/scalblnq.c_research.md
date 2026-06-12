# Research: sources/gcc/libquadmath/math/scalblnq.c

## Purpose
Scales a quad value by `2^n` where `n` is a `long int`, by manipulating the exponent directly.

## Important APIs/Data Structures
- `__float128 scalblnq(__float128 x, long int n)`: exported scaler.
- Constants `two114`, `twom114`, `huge`, and `tiny`.
- `GET_FLT128_WORDS64`, `GET_FLT128_MSW64`, and `SET_FLT128_MSW64`.

## Control Flow
- Extracts the exponent and handles zeros/subnormals first, normalizing subnormals with a temporary multiply by `2^114`.
- Returns `x + x` for NaN or infinity.
- Applies broad cutoffs on `n` to force underflow or overflow early.
- For normal results it rewrites the exponent field directly.
- For subnormal results it adjusts the exponent into range and multiplies by `2^-114` to finish.

## Dependencies
- Includes `quadmath-imp.h`.
- Calls `copysignq` for signed overflow/underflow return values.

## Integration Points
- Long-index variant of `scalbnq`; `ldexpq` wraps the `int` variant while some callers may prefer the `long` exponent interface.
- Shared scaling behavior should stay semantically aligned with `scalbnq`.

## Risks
- Early overflow/underflow cutoffs use hard-coded magnitude thresholds.
- Subnormal normalization and renormalization are representation-specific and can be destabilized by refactoring.

## Test/Build Signals
- The comment explains that exponent manipulation is used instead of actual exponentiation.
- Tests should cover zero, subnormals, normal scaling, overflow, underflow, and NaN/Inf preservation.
