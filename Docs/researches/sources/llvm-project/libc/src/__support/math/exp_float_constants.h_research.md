# Research: sources/llvm-project/libc/src/__support/math/exp_float_constants.h

## Purpose
This header stores float exponential lookup tables for `expf` and related single-precision functions. It is not a public math function body; it is shared infrastructure for neighboring exponential implementations.

## Important APIs/Data Structures
- Main exports: `EXP_M1[195]` and `EXP_M2[128]` provide high and midpoint factors for table-based float e^x reconstruction.
- Constants are generated as hexadecimal floating-point values or raw bit patterns to preserve exact table contents across compilers.
- Namespace placement keeps the data inside `LIBC_NAMESPACE_DECL` and, for half utilities, under `math::*_internal` helper namespaces.

## Control Flow
Most of the file is compile-time data. Where helper functions are present, control flow is a deterministic range-reduction sequence: scale the input, round to an integer index, split high/mid/low parts, read a midpoint table, evaluate a short polynomial, and return the reduced factors. There is no runtime allocation or global mutable state.

## Dependencies
Includes: "src/__support/macros/attributes.h", "src/__support/macros/config.h".
Observed FPUtil calls: none in constant-only storage.
Feature notes: ordinary config/type availability controls only.

## Integration Points
The file is included by one or more `exp*`, `exp2*`, `exp10*`, `expm1*`, or half-precision math headers. The table shape and constant precision are part of the numerical contract with those consumers, because their range-reduction formulas assume exact indices and error bounds.

## Risks
Regenerating constants with different rounding, changing table length, or altering index masks can invalidate the approximation proofs in consumers. Utility functions are also sensitive to target rounding behavior and to whether `float16` support is available at compile time.

## Test/Build Signals
Build signals should confirm all consumers compile with these headers included. Numeric tests should exercise table-index boundaries, residual interval endpoints, denormal reconstruction if applicable, and cross-check generated constants against high-precision references.
