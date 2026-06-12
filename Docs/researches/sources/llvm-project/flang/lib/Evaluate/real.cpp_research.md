# Research: sources/llvm-project/flang/lib/Evaluate/real.cpp

## Purpose

This file implements the template-backed binary real arithmetic used by Flang evaluation. It provides comparison, arithmetic, rounding, conversion, formatting, and several Fortran intrinsic helper operations for `value::Real<W, P>`, then explicitly instantiates the supported real formats.

## Important APIs and Data Structures

- `Real<W, P>` is the binary floating-point value template, where `W` is the integer word/container representation and `P` is binary precision.
- `ValueWithRealFlags<Real<W, P>>` pairs a computed real result with IEEE-style status flags such as invalid argument, divide by zero, overflow, underflow, and inexact.
- `RealFlags`, `RealFlag`, `Rounding`, and `RoundingBits` carry exception and rounding state.
- `Fraction`, `Word`, and wider integer helpers perform significand manipulation, shifts, products, quotient generation, sticky-bit tracking, and normalization.
- Public operations implemented here include `Compare`, `Add`, `Multiply`, `Divide`, `SQRT`, `NEAREST`, `HYPOT`, `MOD`, `MODULO`, `KahanSummation`, `DIM`, `ToWholeNumber`, `Normalize`, `Round`, `Read`, `DumpHexadecimal`, `AsFortran`, `RRSPACING`, `SPACING`, `SET_EXPONENT`, and `FRACTION`.
- Explicit instantiations cover half-like and bfloat-like 16-bit formats, 32-bit, 64-bit, x87 extended, and 128-bit real formats.

## Control Flow

Arithmetic methods first handle exceptional values, then finite arithmetic. `Compare()` returns unordered for NaNs, handles infinities and signed zero, then compares exponent and significand with sign-aware ordering.

`Add()` handles NaN and infinity combinations, orders operands by magnitude, aligns significands, tracks rounding bits from shifted-out data, uses two's complement addition for opposite signs, handles carry growth, and finishes through `NormalizeAndRound()`. `Multiply()` handles NaN, infinity, and zero-by-infinity, multiplies significands into upper/lower products, adjusts exponent and subnormal products, builds rounding bits, and normalizes. `Divide()` handles NaN, infinity, zero divisor, zero dividend, and finite long division, generating quotient, guard, round, and sticky bits before normalization.

`SQRT()` handles NaN, negative values, infinities, and zero. Finite nonzero values are range-reduced when needed, then an exact integer square-root search produces extra precision bits for rounding. `HYPOT()` avoids over/underflow by computing `abs(x) * sqrt(1 + (y/x)^2)` after ordering operands by magnitude. `MOD()` uses a long-division-style repeated subtraction scheme to avoid cancellation from the standard `x - AINT(x/y)*y` formula; `MODULO()` adjusts `MOD()` according to operand signs.

Rounding and encoding converge through `Normalize()`, `Round()`, and `NormalizeAndRound()`. `Normalize()` shifts fractions into representable form, encodes sign/exponent/significand, and handles overflow to infinity or largest finite under directed rounding. `Round()` uses guard/round/sticky state, requested rounding mode, odd significand state, and an x86-compatible underflow exception edge case. Decimal input and output are delegated to the decimal conversion library through `Read()` and `AsFortran()`.

## Dependencies

The file depends on `flang/Evaluate/real.h` for the `Real` template declaration and related types, `int-power.h` for integer power support, `flang/Decimal/decimal.h` for decimal/binary conversions, `flang/Parser/characters.h` for formatting support, and `flang/Common/idioms.h`. It also uses LLVM `raw_ostream` and standard limits. Most bit-level operations come from the evaluator's integer abstractions.

## Integration Points

This implementation is used by constant folding and compile-time evaluation of real expressions and real-valued intrinsics. It directly supports Fortran intrinsic semantics for operations such as SQRT, NEAREST, HYPOT, MOD, MODULO, DIM, RRSPACING, SPACING, SET_EXPONENT, and FRACTION. Formatting through `AsFortran()` and `DumpHexadecimal()` supports diagnostics, constant emission, and debugging. Decimal conversion integration ensures source literals can be read into evaluator values with flags reflecting overflow, inexactness, and invalid input.

The explicit template instantiations define the real formats available to the evaluator: `Real<Integer<16>, 11>`, `Real<Integer<16>, 8>`, `Real<Integer<32>, 24>`, `Real<Integer<64>, 53>`, `Real<X87IntegerContainer, 64>`, and `Real<Integer<128>, 113>`.

## Risks

The highest risks are IEEE edge cases: signaling NaNs, signed zero, infinity arithmetic, subnormal normalization, underflow signaling, directed rounding, and exact tie behavior. Small changes in guard/round/sticky handling can alter both numeric results and exception flags. `MOD()` and `HYPOT()` intentionally avoid naive formulas; replacing them with simpler arithmetic would reintroduce cancellation, overflow, or underflow issues.

`Normalize()` and `Round()` are shared by most arithmetic paths, so regressions there have broad impact. The x86-compatible underflow exception behavior is target-sensitive and easy to break unintentionally. Decimal conversion uses `reinterpret_cast` from the decimal binary representation, so representation layout assumptions must remain aligned with `Real<W, P>`.

## Test and Build Signals

Important tests include constant-folding cases for NaN, signaling NaN, infinities, signed zero, subnormals, overflow, underflow, inexact flags, and all rounding modes. Arithmetic should be checked near exponent boundaries, precision ties, cancellation cases, and divide-by-zero. Intrinsic tests should cover SQRT negative and negative zero, NEAREST at zero/infinity/bounds, HYPOT with very large and very small operands, MOD/MODULO sign behavior, DIM, RRSPACING, SPACING, SET_EXPONENT, FRACTION, and decimal literal read/write round trips.

Build signals include successful template instantiation for all supported formats and compile compatibility with the decimal conversion APIs. Behavioral regressions are most likely to surface in Flang folding tests and semantic/runtime tests that compare folded constants with expected Fortran or IEEE results.
