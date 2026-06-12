# Research: sources/llvm-project/flang-rt/unittests/Runtime/Numeric.cpp

## Purpose
This file tests scalar numeric runtime intrinsic entry points for rounding, floating decomposition, modular arithmetic, model queries, selected kind selection, spacing, exponent manipulation, and real power with integer exponent.

## Important APIs/data structures
The file defines aliases `Int<KIND>` and `Real<KIND>` using `CppTypeFor`. It directly calls many `RTNAME` numeric functions, including `Ceiling`, `Floor`, `ErfcScaled`, `Exponent`, `Fraction`, `IsNaN`, `Mod`, `Modulo`, `Nearest`, `Nint`, `RRSpacing`, `Scale`, `SetExponent`, `SelectedIntKind`, `SelectedRealKind`, `Spacing`, and `FPow` variants.

## Control flow
Each gtest case calls kind-specific runtime functions with representative constants and compares scalar results using exact equality, `EXPECT_NEAR`, `std::isnan`, or `std::isinf`. Conditional blocks cover extended precision only when compile-time macros indicate support.

## Dependencies
Dependencies include `flang/Runtime/numeric.h`, `flang/Common/float128.h`, gtest, `<cmath>`, and `<limits>`. The tests depend on platform feature macros such as `HAS_FLOAT80`, `HAS_LDBL128`, and `HAS_FLOAT128`.

## Integration points
These tests validate low-level runtime functions used by lowered intrinsic calls. They bridge Fortran kind semantics to C++ numeric limits and ensure edge behavior for infinities, NaNs, signed zeros, denormals, and large integer exponents.

## Risks
Floating behavior can vary by platform, especially extended precision, rounding, denormal handling, and math library implementations. Some `FPow` tests reinterpret double bit patterns, so strict-aliasing or representation assumptions are relevant.

## Test/build signals
Passing tests indicate scalar numeric intrinsics match expected Fortran semantics for supported kinds. Failures can signal math library changes, feature macro mismatches, or runtime kind dispatch errors.
