# Research: sources/llvm-project/libc/src/__support/math/sincosf.h

## Purpose
`sincosf.h` implements `math::sincosf(float x, float *sinp, float *cosp)`, computing single-precision sine and cosine together with shared range reduction and polynomial evaluation.

## Important APIs/Data Structures
The public API writes two float outputs. It defines exception tables `EXCEPT_INPUTS`, `EXCEPT_OUTPUTS_SIN`, and `EXCEPT_OUTPUTS_COS` when the accurate pass is not skipped, and relies on `sincosf_utils_internal` for tables and polynomial components.

## Control Flow
The function handles tiny inputs with direct rounded approximations, handles zeros, infinities, and NaNs with fenv/errno behavior, checks rounding-sensitive exception tables, then calls `sincosf_eval` to obtain table and residual components. It combines them with sine/cosine angle-addition formulas and stores both outputs.

## Dependencies
Dependencies include `sincosf_utils.h`, fenv support, `FPBits`, `multiply_add`, rounding-mode helpers, common support, config, optimization, and CPU feature macros.

## Integration Points
This file shares the single-precision trig backend with `sinf.h` and `sinpif.h`. It is the paired-output entry point and therefore reduces duplicated range-reduction cost for callers needing both values.

## Risks
Output pointers are assumed valid. Rounding-mode exception tables must remain synchronized with the polynomial/range-reduction path. Tiny-input formulas differ between FMA and non-FMA targets and are sensitive to underflow and directed rounding.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. Tests should verify paired outputs for all rounding modes, tiny inputs, signed zero, NaN/infinity handling, exception-table inputs, and FMA versus non-FMA utility selection.
