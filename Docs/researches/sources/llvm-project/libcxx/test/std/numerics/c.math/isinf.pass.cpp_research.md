# Research: sources/llvm-project/libcxx/test/std/numerics/c.math/isinf.pass.cpp

## Purpose
This test validates `std::isinf` for floating-point, integral, and convertible-to-floating inputs. It also checks C++23 constexpr classification where supported.

## Important APIs/Data Structures
The tested API is `std::isinf`. `TestFloat` asserts true only for positive and negative infinity. `TestInt` asserts false for integral max, lowest, and zero. `ConvertibleTo<T>` confirms overload availability for user-defined conversions.

## Control Flow
`main()` applies `TestFloat` to all floating-point test types and `TestInt` to all integral test types. The functors execute runtime checks and, for C++23+, `static_assert` the same results. A final block checks convertible float, double, and long double wrappers.

## Dependencies
The file includes `<cassert>`, `<cmath>`, `<limits>`, `test_macros.h`, and `type_algorithms.h`. It is unsupported on Windows.

## Integration Points
This file participates in libc++'s `<cmath>` classification tests and shares structure with `isfinite`, `isnan`, `isnormal`, and `signbit` tests.

## Risks
Platform math-library control is the main risk, hence the Windows exclusion. Signaling NaN handling can be sensitive but the expected result remains non-infinite.

## Test/Build Signals
Passing confirms correct infinity detection, integral overload behavior, convertible argument support, and C++23 constexpr capability where enabled.
