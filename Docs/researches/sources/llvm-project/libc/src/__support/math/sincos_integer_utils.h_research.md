# Research: sources/llvm-project/libc/src/__support/math/sincos_integer_utils.h

## Purpose
`sincos_integer_utils.h` provides high-precision integer/rational utilities for trigonometric range reduction and evaluation. It is designed for very large or exacting argument-reduction paths using precomputed bits of `2/pi`.

## Important APIs/Data Structures
Important data includes `TWO_OVER_PI_LENGTH`, endian-specific `TWO_OVER_PI` byte tables, `PI_OVER_2_M1`, `SIN_COEFF`, and `COS_COEFF`. Important APIs include `trig_range_reduction` and `sin_eval`, operating with `BigInt` and `Frac128` style fixed-point values.

## Control Flow
The range reducer extracts enough bits of `2/pi` for the input exponent and mantissa, forms a fixed-point product, determines quadrant `k`, and produces a fractional residual. The evaluator then uses fixed-point polynomial coefficients and quadrant/sign information to return a double result.

## Dependencies
Dependencies include byte utilities, `FPBits`, `PolyEval`, `multiply_add`, `big_int.h`, `frac128.h`, config and optimization macros, and math extras. The file contains explicit endian handling.

## Integration Points
`sin_integer_eval.h` includes this file for an integer-based sine implementation path. It can also serve as a reference-style reduction utility for other high-precision trig paths.

## Risks
Endian table layout and bit indexing are correctness-critical. Large fixed-point products can fail subtly if exponent offsets or carry handling change. Polynomial coefficients are tied to the residual range produced by `trig_range_reduction`.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. Tests should include both endian configurations where possible, very large magnitude inputs, quadrant boundary cases, and agreement with high-precision references for reduction and final sine evaluation.
