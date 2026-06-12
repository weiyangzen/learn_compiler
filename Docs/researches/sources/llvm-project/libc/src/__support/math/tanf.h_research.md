# Research: sources/llvm-project/libc/src/__support/math/tanf.h

## Purpose
implements single-precision `tanf` using special tiny handling, a small-argument minimax polynomial, shared `sincosf` range reduction, and a table of hard rounding exceptions.

## Important APIs/Data Structures
`math::tanf(float)` is exported. `tanf_internal::TANF_EXCEPTS` captures known difficult inputs when the accurate pass is enabled.

- Includes: `"sincosf_utils.h"`, `"src/__support/FPUtil/FEnvImpl.h"`, `"src/__support/FPUtil/FPBits.h"`, `"src/__support/FPUtil/PolyEval.h"`, `"src/__support/FPUtil/except_value_utils.h"`, `"src/__support/FPUtil/multiply_add.h"`, `"src/__support/FPUtil/nearest_integer.h"`, `"src/__support/macros/config.h"`, `"src/__support/macros/optimization.h"`, `"src/__support/macros/properties/cpu_features.h"`.
- Visible symbols detected in this file: `N_EXCEPTS`, `TANF_EXCEPTS`, `tanf`.
- Feature/config gates present: `LIBC_MATH_HAS_SKIP_ACCURATE_PASS`.

## Control Flow
The function returns signed zero directly, rounds tiny inputs with an FMA-style perturbation, evaluates a degree-9 odd polynomial for `|x| < pi/32`, handles NaN/infinity and large exceptional values, then computes `sin(x)/cos(x)` from `sincosf_eval` results.

## Dependencies
It depends on `sincosf_utils.h`, `FPBits`, fenv and exception-value helpers, polynomial evaluation, multiply-add, nearest-integer utilities, and optional CPU FMA macros.

## Integration Points
This is the float backend for libc `tanf`; it reuses the same sine/cosine reduction path as `sinf`, `cosf`, and `sincosf` so table and reduction changes affect all of them.

## Risks
Risks include hard-to-round cases hidden behind exception tables, FMA/non-FMA tiny behavior, large-input reduction accuracy, and quotient cancellation near tangent poles.

## Test/Build Signals
Test signals should cover exhaustive or high-density float inputs, the listed exception inputs, all rounding modes, FMA and non-FMA builds, and NaN/infinity errno/fenv behavior.
