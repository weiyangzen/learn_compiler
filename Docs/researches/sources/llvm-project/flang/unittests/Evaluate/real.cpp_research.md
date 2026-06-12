# Research: sources/llvm-project/flang/unittests/Evaluate/real.cpp

## Purpose
This standalone test is a broad regression suite for Flang's compile-time real-number model. It covers real kinds, classification, comparison, conversion, rounding, parsing, formatting, and arithmetic-like helper behavior.

## Important APIs/Data Structures
- `Scalar<Type<TypeCategory::Real, K>>` aliases such as `Real2`, `Real3`, `Real4`, `Real8`, `Real10`, and `Real16`.
- `Integer4` and `Integer8` provide integer conversion partners.
- `ValueWithRealFlags` carries real results plus flags such as overflow.
- `Rounding` and `RoundingMode` model target rounding.
- Real methods under test include `IsNegative`, `IsNotANumber`, `IsInfinite`, `IsZero`, `Exponent`, `RawBits`, `ABS`, `Negate`, `Compare`, `FromInteger`, `ToInteger`, `ToWholeNumber`, decimal conversion, and hexadecimal dumping.

## Control Flow
The file defines reusable templated test routines, then applies them to supported real kinds and rounding modes. It checks special values first, then integer conversion and round-trip behavior, decimal parsing/printing consistency, power helpers, and raw hexadecimal representations.

## Dependencies
It includes `flang/Evaluate/type.h`, floating-point testing helpers, the nongtest harness, LLVM raw streams, and standard math/conversion headers. It requires exception/RTTI build settings in the CMake file.

## Integration Points
The real scalar implementation is used by constant folding for real and complex expressions. Decimal conversion and host compatibility are tied to literal parsing and compile-time intrinsic evaluation.

## Risks
Real behavior is sensitive to platform floating-point support, especially for extended kinds such as 10- and 16-byte reals. Exact formatting and rounding expectations can fail when representation assumptions change.

## Test/Build Signals
Built as the `real` target in `Evaluate/CMakeLists.txt`. Passing is a high-value signal for Flang's real constant evaluation and conversion machinery.
