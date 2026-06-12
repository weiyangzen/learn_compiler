# Research: sources/llvm-project/flang/lib/Evaluate/complex.cpp

## Purpose

`complex.cpp` implements arithmetic, summation, formatting, and explicit template instantiation for Flang's compile-time complex numeric value type.

## Important APIs and Data Structures

- `value::Complex<R>` stores real and imaginary parts of real type `R`.
- `ValueWithRealFlags<Complex<R>>` returns arithmetic results plus accumulated real exception flags.
- `Add`, `Subtract`, `Multiply`, `Divide`, and `KahanSummation` implement complex operations.
- `DumpHexadecimal()` and `AsFortran()` render complex values for diagnostics and dumps.
- Explicit instantiations cover real precisions 11, 8, 24, 53, x87 64, and 113.

## Control Flow

Addition and subtraction operate component-wise while accumulating flags from each real operation. Multiplication uses the standard `(ac - bd, ad + bc)` formula. Division first tries the naive formula when the denominator does not overflow or underflow; if that path is numerically unsafe, it clears flags and switches to a scaled algorithm based on the larger denominator component. Kahan summation delegates correction handling separately to real and imaginary parts.

## Dependencies

The implementation depends on `flang/Evaluate/complex.h` for type declarations and real arithmetic APIs, and LLVM raw streams for Fortran rendering. It relies on the real part type to provide arithmetic, comparison, absolute value, flag accumulation, and hexadecimal formatting.

## Integration Points

Complex constant folding and intrinsic folding use these operations through `Scalar<TypeCategory::Complex>`. `fold-complex.cpp` folds complex constructors, products, sums, dot products, and host-runtime complex intrinsics on top of this value layer. Diagnostics consume `AsFortran()` and dumps consume `DumpHexadecimal()`.

## Risks

Complex division is numerically sensitive; incorrectly selecting or implementing the scaled path can create avoidable overflow, underflow, or inaccurate results. Flag accumulation affects compile-time warnings, so clearing flags before the fallback path must remain intentional. Template instantiations must stay aligned with supported real kinds and target formats.

## Test and Build Signals

Tests should cover complex arithmetic across all supported kinds, division by large and tiny components, overflow and underflow flag propagation, Kahan summation, and string formatting. Build signals include successful explicit instantiation for each listed real representation.
