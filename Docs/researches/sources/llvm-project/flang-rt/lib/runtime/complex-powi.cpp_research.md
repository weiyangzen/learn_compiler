# Research: sources/llvm-project/flang-rt/lib/runtime/complex-powi.cpp

## Purpose
Implements complex exponentiation by integer powers for the Fortran runtime, including single, double, and quad precision variants where supported.

## Important APIs/data structures
The central template is `tgpowi(C base, I exp)`, which implements exponentiation by squaring. Exported C ABI routines include `RTNAME(cpowi)`, `RTNAME(zpowi)`, `RTNAME(cpowk)`, `RTNAME(zpowk)`, and quad forms `RTNAME(cqpowi)`/`RTNAME(cqpowk)` depending on compiler complex support. Fallback structs `Fcomplex`, `Dcomplex`, and `Qcomplex` model ABI-safe complex values when `_Complex` is unavailable.

## Control flow
For positive powers, the loop multiplies the accumulator when the current exponent bit is set, squares the base, and shifts the exponent. For negative powers, it computes the positive power and returns its reciprocal. The exported wrappers map ABI-level complex representations to `rtcmplx::complex` or C `_Complex` and back.

## Dependencies
Uses `flang/Common/float128.h`, `flang/Runtime/cpp-type.h`, `flang/Runtime/entry-names.h`, and standard integer/limits headers. Quad support depends on `HAS_FLOAT128` and compiler/platform complex ABI capabilities.

## Integration points
Called by generated code for complex `**` with integer exponent when the operation is lowered to runtime support. ABI naming is coordinated through `RTNAME`.

## Risks
Complex ABI layout varies across compilers and platforms, especially for `_Complex` and `__float128` cases. Negative exponents can divide by zero or overflow/underflow according to floating semantics. The implementation must avoid undefined behavior around signed integer negation at the minimum value.

## Test/build signals
Tests should cover positive, zero, negative, and minimum integer exponents; zero bases; real-only and imaginary-only inputs; and all enabled precisions. Build coverage should include configurations with and without native complex/float128 support. No local build or test was run for this research note.
