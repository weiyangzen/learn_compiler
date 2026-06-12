# Research: sources/llvm-project/compiler-rt/lib/nsan/tests/NSanUnitTest.cpp

## Purpose
This file provides focused GoogleTest unit coverage for NSan's ULP-difference helper logic.

## Important APIs/Data Structures
The central helper is `TestFT<FT, next>`, parameterized by floating-point type and a next-representable-value function. It tests `GetULPDiff`, `FTInfo<FT>::kMantissaBits`, and `kMaxULPDiff`. Test cases are `NSanTest.Float`, `NSanTest.Double`, and `NSanTest.Float128`.

## Control Flow
`TestFT` checks zero and signed-zero cases, one-ULP movement around zero and 2.0, same-sign positive/negative random values, and larger differences across exponent intervals using mantissa size. The `__float128` test is intentionally basic because there is no `nextafter<__float128>` helper in this file.

## Dependencies
The file includes `../nsan.h`, GoogleTest, and `<cmath>`. It runs inside namespace `__nsan` to access NSan internals directly.

## Integration Points
The test validates helper logic used by `nsan.cpp` diagnostics when reporting relative error and ULP estimates for consistency warnings.

## Risks
Coverage is intentionally narrow. It does not test `long double`, NaN/infinity, or all cross-sign large-distance cases. The correctness of `GetULPDiff` remains coupled to floating-point representation assumptions in `nsan.h`.

## Test/Build Signals
Passing the three GoogleTest cases indicates basic ULP calculations for `float`, `double`, and `__float128` remain stable. Build with `-fsanitize=numerical` additionally validates that the unit test links against the NSan runtime.
