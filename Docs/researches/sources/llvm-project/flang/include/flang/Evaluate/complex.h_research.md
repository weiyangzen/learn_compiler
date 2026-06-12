# Research: sources/llvm-project/flang/include/flang/Evaluate/complex.h

## Purpose
This header defines `value::Complex<REAL_TYPE>`, the compile-time value representation for Fortran complex scalars. It layers complex arithmetic and formatting on top of the `Real<>` model used by the evaluator.

## Important APIs/data structures
`Complex` stores real and imaginary `Part` values, where `Part` is the underlying real type. Public operations include `REAL`, `AIMAG`, `CONJG`, `Negate`, `Equals`, zero/infinity/NaN predicates, `FromInteger`, arithmetic operations, `KahanSummation`, `ABS`, subnormal flushing, `NotANumber`, `DumpHexadecimal`, and `AsFortran`.

Arithmetic returns `ValueWithRealFlags<Complex>` or `ValueWithRealFlags<Part>` so floating-point exceptions and rounding diagnostics survive folding.

## Control flow
Simple accessors and predicates directly delegate to the two real components. `FromInteger` converts only the real component and accumulates flags into the result. The arithmetic bodies are declared here and implemented elsewhere, with default rounding sourced from `TargetCharacteristics::defaultRounding`.

## Dependencies
The header includes `formatting.h` and `real.h`, and uses `llvm::raw_ostream`, `ValueWithRealFlags`, `Rounding`, and `TargetCharacteristics`.

## Integration points
`Complex` is the scalar payload for `TypeCategory::Complex` constants and expression operations in `expression.h`. Intrinsic folding can use `ABS`, conjugation, arithmetic, and NaN/infinity predicates.

## Risks
Complex equality has both bitwise `operator==` and Fortran-style `Equals`; using the wrong one can mishandle signed zero or NaN semantics. Arithmetic and `ABS` depend on real rounding/flag handling, so bugs in `Real<>` propagate here. The header itself notes missing unit testing.

## Test/build signals
Extern template declarations cover supported real formats: half, single, double, x87, and quad. Tests should cover component extraction, complex construction from integers, signed zeros, NaNs, infinities, Kahan summation correction, and formatted output.
