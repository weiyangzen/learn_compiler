# Research: sources/llvm-project/libc/src/__support/math/expxf16_utils.h

## Purpose
This header collects shared half-precision exponential-family helpers for exp2, sinh/cosh style evaluation, and logarithm tables. It is not a public math function body; it is shared infrastructure for neighboring exponential implementations.

## Important APIs/Data Structures
- Main exports: `exp2_range_reduction`, `eval_sinh_or_cosh<IsSinh>`, `EXP2_MID_5_BITS`, `LOGF_F`, `LOG2F_F`, `LOG10F_F`, and `ONE_OVER_F_F` are the main reusable data/functions.
- Constants are generated as hexadecimal floating-point values or raw bit patterns to preserve exact table contents across compilers.
- Namespace placement keeps the data inside `LIBC_NAMESPACE_DECL` and, for half utilities, under `math::*_internal` helper namespaces.

## Control Flow
Most of the file is compile-time data. Where helper functions are present, control flow is a deterministic range-reduction sequence: scale the input, round to an integer index, split high/mid/low parts, read a midpoint table, evaluate a short polynomial, and return the reduced factors. There is no runtime allocation or global mutable state.

## Dependencies
Includes: "hdr/stdint_proxy.h", "src/__support/FPUtil/FPBits.h", "src/__support/FPUtil/cast.h", "src/__support/FPUtil/multiply_add.h", "src/__support/FPUtil/nearest_integer.h", "src/__support/macros/attributes.h", "src/__support/macros/config.h", "src/__support/math/exp10_float16_constants.h", "src/__support/math/expf16_utils.h".
Observed FPUtil calls: `fputil::FPBits`, `fputil::cast`, `fputil::multiply_add`, `fputil::nearest_integer`, `fputil::polyeval`.
Feature notes: ordinary config/type availability controls only.

## Integration Points
The file is included by one or more `exp*`, `exp2*`, `exp10*`, `expm1*`, or half-precision math headers. The table shape and constant precision are part of the numerical contract with those consumers, because their range-reduction formulas assume exact indices and error bounds.

## Risks
Regenerating constants with different rounding, changing table length, or altering index masks can invalidate the approximation proofs in consumers. Utility functions are also sensitive to target rounding behavior and to whether `float16` support is available at compile time.

## Test/Build Signals
Build signals should confirm all consumers compile with these headers included. Numeric tests should exercise table-index boundaries, residual interval endpoints, denormal reconstruction if applicable, and cross-check generated constants against high-precision references.
