# Research: sources/gcc/libquadmath/math/nearbyintq.c

## Purpose
Rounds a quad value to an integral value using the current rounding mode while suppressing inexact exceptions, matching `nearbyint`.

## Important APIs/Data Structures
- `__float128 nearbyintq(__float128 x)`: exported rounding routine.
- `TWO112[2]`: large constants used to trigger rounding via addition/subtraction.
- `fenv_t`, `feholdexcept`, `fesetenv`, `math_opt_barrier`, and `math_force_eval`.

## Control Flow
- Decodes sign and exponent to identify three regions: `|x| < 1`, fractional values with `0 <= exponent < 112`, and already-integral / non-finite values.
- For small fractional inputs it saves the environment, performs the add/subtract rounding trick, restores the environment, and reapplies the original sign bit.
- For already integral values it returns `x`, and for infinities/NaNs it returns `x + x`.
- The general fractional path repeats the environment-save, rounding, force-eval, and restore sequence without sign rewriting.

## Dependencies
- Includes `quadmath-imp.h`.
- Depends on working floating-point environment support.

## Integration Points
- Used by `lrintq` and `llrintq` to probe overflow edges without permanently changing exception state.
- Shares the same add/subtract rounding idiom as `rintq`, but with environment preservation.

## Risks
- This file depends on `fenv` functions doing exactly what libm expects; weak or emulated `fenv` support can change behavior.
- The distinction from `rintq` is mostly about exception handling, so seemingly small edits can erase the semantic difference.

## Test/Build Signals
- The file comment documents the method and notes the inexact-flag behavior.
- Tests should compare behavior against `rintq` under multiple rounding modes and verify suppression of unwanted exception state.
