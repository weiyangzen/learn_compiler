# Research: sources/llvm-project/libc/src/__support/math/tanhf16.h

## Purpose
implements half-precision `tanhf16`, including tiny directed-rounding behavior, saturation to one, exception-table corrections, and a middle-range exp reduction.

## Important APIs/Data Structures
`math::tanhf16(float16)` is exported under `LIBC_TYPES_HAS_FLOAT16`; it uses `TANHF16_EXCEPTS`, `EXP2_MID_5_BITS`, `LOG2F_E`, and `LOGF_2` from half exponential utilities.

- Includes: `"include/llvm-libc-macros/float16-macros.h"`, `"expxf16_utils.h"`, `"hdr/fenv_macros.h"`, `"src/__support/CPP/array.h"`, `"src/__support/FPUtil/FEnvImpl.h"`, `"src/__support/FPUtil/FPBits.h"`, `"src/__support/FPUtil/PolyEval.h"`, `"src/__support/FPUtil/cast.h"`, `"src/__support/FPUtil/except_value_utils.h"`, `"src/__support/FPUtil/multiply_add.h"`, plus additional support headers.
- Visible symbols detected in this file: `tanhf16`, `TANHF16_EXCEPTS`.
- Feature/config gates present: `LIBC_TYPES_HAS_FLOAT16`, `LIBC_MATH_HAS_SKIP_ACCURATE_PASS`.

## Control Flow
The function first handles NaNs, tiny negative subnormal-directed cases, small Taylor-polynomial inputs, infinities, and saturation thresholds. Remaining inputs compute `hi+mid+lo` reduction for `e^(2x)` and return the rational tanh expression narrowed to float16.

## Dependencies
It depends on `expxf16_utils.h`, half `FPBits`, fenv and rounding helpers, array/table support, polynomial evaluation, multiply-add, nearest-integer, and cast helpers.

## Integration Points
This is the float16 hyperbolic tangent backend and shares half exponential constants with other float16 exp-family math functions.

## Risks
High-sensitivity areas are exact half thresholds, fenv inexact/invalid behavior, exception-table maintenance, and consistent saturation under directed rounding.

## Test/Build Signals
Signals include exhaustive half tests, NaN/signaling-NaN tests, saturation threshold tests, directed rounding near zero and one, and float16 feature-gated builds.
