# Research: sources/llvm-project/libc/src/__support/math/tanpif.h

## Purpose
implements single-precision `tanpi`, returning `tan(pi * x)` with explicit integer, half-integer pole, and NaN/infinity handling.

## Important APIs/Data Structures
`math::tanpif(float)` is exported. `TANPIF_EXCEPTS` contains difficult rounding inputs and `sincospif_eval` supplies pi-scaled range reduction.

- Includes: `"sincosf_utils.h"`, `"src/__support/FPUtil/FEnvImpl.h"`, `"src/__support/FPUtil/FPBits.h"`, `"src/__support/FPUtil/cast.h"`, `"src/__support/FPUtil/except_value_utils.h"`, `"src/__support/FPUtil/multiply_add.h"`, `"src/__support/common.h"`, `"src/__support/macros/config.h"`, `"src/__support/macros/optimization.h"`.
- Visible symbols detected in this file: `tanpif`, `N_EXCEPTS`, `TANPIF_EXCEPTS`.
- Feature/config gates present: `LIBC_MATH_HAS_SKIP_ACCURATE_PASS`.

## Control Flow
The function preserves signed zero, checks low-magnitude hard cases, returns signed zero for large finite integer-valued floats, handles NaN/infinity invalid cases, evaluates pi-scaled sine/cosine components, and raises divide-by-zero at half-integer poles before returning signed infinity.

## Dependencies
It depends on `sincosf_utils.h`, `FPBits`, cast and multiply-add helpers, fenv/errno support, exception-value lookup, and common libc macros.

## Integration Points
This is the float `tanpi` implementation and shares pi-scaled reduction infrastructure with pi-scaled sine/cosine implementations.

## Risks
Risks include exact half-integer pole detection, sign selection for pole infinities, large finite integer classification, and exception-table accuracy.

## Test/Build Signals
Test signals include integer and half-integer arguments, all rounding modes for exception values, NaN/infinity fenv behavior, and dense tests over the reduced interval.
