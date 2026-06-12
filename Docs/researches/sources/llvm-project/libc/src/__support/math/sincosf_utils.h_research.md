# Research: sources/llvm-project/libc/src/__support/math/sincosf_utils.h

## Purpose
`sincosf_utils.h` contains shared single-precision sine/cosine tables, range-reduction aliases, and polynomial evaluators for `sinf`, `cosf`, `sincosf`, and `sinpif` style functions.

## Important APIs/Data Structures
It exposes `SIN_K_PI_OVER_32`, `sincosf_poly_eval`, `sincosf_eval`, `range_reduction_sincospi`, and `sincospif_eval`. It aliases either the FMA or non-FMA range-reduction namespace based on `LIBC_TARGET_CPU_HAS_FMA_DOUBLE`.

## Control Flow
Callers pass a double-converted float and absolute-bit classification. The utility chooses small or large range reduction, looks up sine/cosine of `k*pi/32`, evaluates local sine and cosine-minus-one polynomials, and returns components for final angle-addition formulas.

## Dependencies
Dependencies include `FPBits`, `PolyEval`, config macros, CPU feature macros, and either `range_reduction_fma.h` or `range_reduction.h`.

## Integration Points
`sinf.h`, `sincosf.h`, and `sinpif.h` use this shared code to avoid duplicating table and polynomial logic. It is the central single-precision trig utility for double-intermediate builds.

## Risks
The table covers periodic multiples modulo 64, so quotient handling must remain aligned with reduction functions. Macro selection changes both precision and thresholds, so callers must not assume a fixed `FAST_PASS_BOUND`.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. Tests should exercise callers under FMA and non-FMA builds, including large range reduction, table wraparound, polynomial residuals near endpoints, and pi-scaled paths.
