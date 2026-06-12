# Research: sources/llvm-project/libc/src/__support/math/expf16_utils.h

## Purpose
This header contains half-precision e^x range-reduction tables and the `ExpRangeReduction` helper used by `expf16` and related utilities. It is not a public math function body; it is shared infrastructure for neighboring exponential implementations.

## Important APIs/Data Structures
- Main exports: `EXP_HI`, `EXP_MID`, and `exp_range_reduction(float16)` split a half input into high/mid table products plus a residual polynomial term.
- Constants are generated as hexadecimal floating-point values or raw bit patterns to preserve exact table contents across compilers.
- Namespace placement keeps the data inside `LIBC_NAMESPACE_DECL` and, for half utilities, under `math::*_internal` helper namespaces.

## Control Flow
Most of the file is compile-time data. Where helper functions are present, control flow is a deterministic range-reduction sequence: scale the input, round to an integer index, split high/mid/low parts, read a midpoint table, evaluate a short polynomial, and return the reduced factors. There is no runtime allocation or global mutable state.

## Dependencies
Includes: "include/llvm-libc-macros/float16-macros.h", "src/__support/CPP/array.h", "src/__support/FPUtil/PolyEval.h", "src/__support/FPUtil/nearest_integer.h", "src/__support/macros/properties/types.h".
Observed FPUtil calls: `fputil::multiply_add`, `fputil::nearest_integer`, `fputil::polyeval`.
Feature notes: compiled only when `_Float16` support is enabled.

## Integration Points
The file is included by one or more `exp*`, `exp2*`, `exp10*`, `expm1*`, or half-precision math headers. The table shape and constant precision are part of the numerical contract with those consumers, because their range-reduction formulas assume exact indices and error bounds.

## Risks
Regenerating constants with different rounding, changing table length, or altering index masks can invalidate the approximation proofs in consumers. Utility functions are also sensitive to target rounding behavior and to whether `float16` support is available at compile time.

## Test/Build Signals
Build signals should confirm all consumers compile with these headers included. Numeric tests should exercise table-index boundaries, residual interval endpoints, denormal reconstruction if applicable, and cross-check generated constants against high-precision references.
