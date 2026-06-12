# Research: sources/llvm-project/libc/src/__support/math/tanpif16.h

## Purpose
implements half-precision `tanpi`, returning `tan(pi * x)` with half-specific exception entries and pole handling.

## Important APIs/Data Structures
`math::tanpif16(float16)` is exported under `LIBC_TYPES_HAS_FLOAT16`; `TANPIF16_EXCEPTS` records many half hard-rounding cases.

- Includes: `"include/llvm-libc-macros/float16-macros.h"`, `"hdr/errno_macros.h"`, `"hdr/fenv_macros.h"`, `"sincosf16_utils.h"`, `"src/__support/FPUtil/FEnvImpl.h"`, `"src/__support/FPUtil/FPBits.h"`, `"src/__support/FPUtil/cast.h"`, `"src/__support/FPUtil/except_value_utils.h"`, `"src/__support/FPUtil/multiply_add.h"`, `"src/__support/macros/optimization.h"`.
- Visible symbols detected in this file: `tanpif16`, `N_EXCEPTS`, `TANPIF16_EXCEPTS`.
- Feature/config gates present: `LIBC_TYPES_HAS_FLOAT16`, `LIBC_MATH_HAS_SKIP_ACCURATE_PASS`.

## Control Flow
The function preserves signed zero, consults exception entries, returns signed zero for large finite integer-valued half inputs, handles NaN/infinity invalid cases, computes pi-scaled reduction with `sincospif16_eval`, and raises divide-by-zero for half-integer poles.

## Dependencies
It depends on float16 macros, fenv/errno macros, `sincosf16_utils.h`, half `FPBits`, cast/multiply-add helpers, and exception-value lookup.

## Integration Points
It backs the public float16 `tanpi` entrypoint and shares pi-scaled reduction with `sinpif16`.

## Risks
Risks are pole detection in narrowed precision, maintaining a large exception table, signed-infinity selection, and feature-gated compilation.

## Test/Build Signals
Signals include exhaustive float16 tests, half-integer pole tests with `FE_DIVBYZERO`, NaN/infinity invalid tests, and `LIBC_TYPES_HAS_FLOAT16` build coverage.
