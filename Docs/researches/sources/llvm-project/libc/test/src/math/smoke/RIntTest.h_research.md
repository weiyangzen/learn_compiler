# Research: sources/llvm-project/libc/test/src/math/smoke/RIntTest.h

## Purpose
Defines reusable tests for `rint` variants, which round according to the current fenv mode and raise inexact for non-integral inputs.

## Important APIs/Data Structures
`RIntTestTemplate<T>` derives from `FEnvSafeTest`, accepts `T (*)(T)`, uses `ROUNDING_MODES`, and relies on `FPBits<T>` plus typed constants.

## Control Flow
The fixture checks special numbers, sets each supported rounding mode, then verifies fractional and subnormal rounding behavior including exception expectations.

## Dependencies
Includes `FEnvImpl`, `FPBits`, `FEnvSafeTest`, `FPMatcher`, `Test`, `hdr/fenv_macros.h`, and `hdr/math_macros.h`.

## Integration Points
Concrete `rint*` tests include this template to share fenv-sensitive coverage across FP types.

## Risks
`rint` differs from `nearbyint` specifically in `FE_INEXACT` signaling; tests can fail if the numeric rounding is right but exception state is wrong.

## Test/Build Signals
Passing tests confirm rounding-mode sensitivity, special-value preservation, and proper inexact exception behavior.
