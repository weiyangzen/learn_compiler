# Research: sources/llvm-project/libc/src/__support/math/tanf16.h

## Purpose
implements half-precision `tanf16` with exhaustive-friendly special cases, small-polynomial evaluation, and half-precision sine/cosine range reduction.

## Important APIs/Data Structures
`math::tanf16(float16)` is exported under `LIBC_TYPES_HAS_FLOAT16`; `TANF16_EXCEPTS` records half-precision hard-rounding cases.

- Includes: `"include/llvm-libc-macros/float16-macros.h"`, `"hdr/errno_macros.h"`, `"hdr/fenv_macros.h"`, `"sincosf16_utils.h"`, `"src/__support/FPUtil/FEnvImpl.h"`, `"src/__support/FPUtil/FPBits.h"`, `"src/__support/FPUtil/cast.h"`, `"src/__support/FPUtil/except_value_utils.h"`, `"src/__support/FPUtil/multiply_add.h"`, `"src/__support/macros/optimization.h"`.
- Visible symbols detected in this file: `tanf16`, `N_EXCEPTS`, `TANF16_EXCEPTS`.
- Feature/config gates present: `LIBC_TYPES_HAS_FLOAT16`, `LIBC_MATH_HAS_SKIP_ACCURATE_PASS`.

## Control Flow
The function checks exceptional rounding-table entries, preserves signed zero, handles very tiny values according to the active rounding mode, uses a degree-6 odd polynomial for small inputs, reports invalid for infinities, and otherwise forms `sin/cos` using `sincosf16_eval`.

## Dependencies
It depends on float16 macros, half-precision `FPBits`, fenv/errno macros, cast and multiply-add helpers, `sincosf16_utils.h`, and exception-value lookup support.

## Integration Points
It serves the public float16 tangent entrypoint and shares range-reduction utilities with `sinpif16` and `tanpif16`.

## Risks
The key risks are rounding-mode handling for subnormal/tiny inputs, maintaining the exception table, pole-adjacent division, and ensuring the header is absent on targets without float16.

## Test/Build Signals
Build and test signals include `LIBC_TYPES_HAS_FLOAT16` on/off builds, exhaustive half input tests, fenv invalid checks for infinities, and directed-rounding cases near zero and poles.
