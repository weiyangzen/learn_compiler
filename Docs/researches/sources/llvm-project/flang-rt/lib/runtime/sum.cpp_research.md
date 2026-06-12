# Research: sources/llvm-project/flang-rt/lib/runtime/sum.cpp

## Purpose

`sum.cpp` implements the Fortran `SUM` intrinsic for integer, unsigned, real, and complex operands, including scalar total reductions and `DIM=` partial reductions. Real and complex sums use compensated summation to reduce floating-point cancellation.

## Important APIs/Data Structures

- `IntegerSumAccumulator<INTERMEDIATE>` accumulates integer and unsigned sums in a chosen intermediate type.
- `RealSumAccumulator<INTERMEDIATE>` implements Kahan-style compensated summation with `sum_` and `correction_`.
- `ComplexSumAccumulator<PART>` sums real and imaginary parts using two `RealSumAccumulator` instances.
- Public entry points include `SumInteger*`, `SumUnsigned*`, `SumReal*`, `CppSumComplex*`, and `SumDim`.

## Control Flow

Scalar entry points call `GetTotalReduction` with the descriptor, source location, `DIM`, optional mask, and a type-appropriate accumulator. The shared reduction template performs descriptor validation and iteration.

`IntegerSumAccumulator` starts at zero and adds each element directly to the intermediate accumulator.

`RealSumAccumulator` computes `next = x - correction_`, adds it to `sum_`, and updates `correction_` from the rounding error. If the correction computation produces a NaN, usually from `Inf - Inf`, it falls back to direct addition and resets the correction.

`ComplexSumAccumulator` splits each complex element into real and imaginary parts and accumulates each independently. Complex scalar results are returned through an output reference.

`SumDim` delegates to `TypedPartialNumericReduction`, which dispatches based on descriptor type and kind and allocates/populates the result descriptor.

## Dependencies

- `flang-rt/runtime/reduction-templates.h` provides total and partial numeric reduction drivers.
- `flang/Runtime/reduction.h` declares the public runtime ABI.
- `flang/Common/float128.h` and feature macros gate extended real/complex support.
- `<complex>`, `<cfloat>`, and `<cinttypes>` support C++ scalar types and formatting-related definitions.
- `Descriptor`, `TypeCategory`, and `CppTypeFor` connect Fortran type/kind to C++ element types.

## Integration Points

- Lowered `SUM` calls choose kind-specific scalar APIs or the generic `SumDim` descriptor API.
- `SUM` shares reduction traversal with other reductions, so mask handling, `DIM` validation, lower bounds, and allocation semantics are consistent across intrinsics.
- Complex APIs use `CppSumComplex*` names and output references to avoid ABI issues with returning complex values directly.

## Risks

- Integer sums do not check overflow; they follow native wrap/overflow behavior of the selected intermediate/result types.
- Compensated summation improves but does not guarantee reproducible results across traversal changes or different floating formats.
- Real and complex kinds 2 and 3 are explicitly TODO and not implemented here.
- Extended kind support is conditional; tests and lowering must respect platform feature availability.

## Test/Build Signals

- Tests should cover masked and unmasked total sums, `DIM=` sums, zero-sized arrays, non-default lower bounds, and all supported kinds.
- Floating tests should include cancellation-sensitive cases plus infinities and NaNs to exercise correction reset behavior.
- Build configurations with and without 128-bit integers, float80, and float128 should be checked.
- Complex tests should validate real and imaginary accumulation independently.
