# Research: sources/llvm-project/flang/include/flang/Evaluate/real.h

## Purpose
This header implements compile-time IEEE binary floating-point values for Flang evaluation. `Real<WORD, PREC>` models multiple Fortran real formats using an integer word container and explicit precision metadata.

## Important APIs/data structures
`Real` exposes IEEE classification (`IsNotANumber`, `IsQuietNaN`, `IsSignalingNaN`, `IsInfinite`, `IsFinite`, `IsZero`, `IsSubnormal`, `IsNormal`), sign operations, comparison, arithmetic, `SQRT`, `NEAREST`, `HYPOT`, `DIM`, `MOD`, `MODULO`, `KahanSummation`, exponent/spacing inquiries, `SCALE`, subnormal flushing, NaN/zero/infinity constructors, integer conversion, real-format conversion, raw bits, parsing, hex dump, and Fortran formatting.

Static characteristics come from `common::RealCharacteristics`, including exponent bits, bias, significand bits, decimal precision/range, and implicit-MSB behavior.

## Control flow
Operations work by unpacking sign/exponent/fraction fields, normalizing fractions, applying rounding via `RoundingBits`, and returning `ValueWithRealFlags<Real>`. `FromInteger` and `Convert` compute lost bits and round according to target rounding. `ToInteger` rounds to whole number, shifts fraction bits, converts through `Integer<>`, and clamps on overflow.

## Dependencies
The header depends on `formatting.h`, `integer.h`, `rounding-bits.h`, common real characteristics, `target.h`, and LLVM raw ostream declarations.

## Integration points
`Complex<>` delegates component arithmetic to `Real<>`. Constant folding for real expressions and intrinsics consumes this class. `TargetCharacteristics::defaultRounding` and real flags connect it to target semantics and diagnostics.

## Risks
x87 80-bit handling has special NaN/infinity rules. Rounding, subnormal, overflow, and signed-zero behavior are subtle and target-dependent. The class intentionally has no double-double support. Host ABI alignment is explicitly managed for code generation safety.

## Test/build signals
Extern templates cover half, alternate half, single, double, x87 extended, and quad. Tests should cover all classifications, boundary exponents, subnormals, conversions, rounding modes, NaN propagation, signed zero formatting, integer overflow conversion, and `SCALE` two-step paths.
