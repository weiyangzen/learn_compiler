# Research: sources/llvm-project/libcxx/test/std/numerics/c.math/ctgmath.pass.cpp

## Purpose
This test verifies that libc++ still provides `<ctgmath>` as an extension even though the header was deprecated in C++17 and removed from the C++20 standard.

## Important APIs/Data Structures
The test includes `<ctgmath>`, constructs `std::complex<double>`, and calls `std::sin(0)`. These checks confirm the header brings in the expected complex and math declarations.

## Control Flow
`main()` creates a complex value, suppresses unused-variable warnings, calls `std::sin` with an integer zero, and returns success.

## Dependencies
The file includes `<ctgmath>` and `test_macros.h`. It uses `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS` to avoid deprecation warnings from failing the test.

## Integration Points
This is a libc++ extension compatibility test. It checks that legacy users can still include `<ctgmath>` and receive usable C++ math/complex declarations.

## Risks
Because the header is removed from modern standards but retained by libc++, portability outside libc++ is intentionally limited. The test is mostly compile-time smoke coverage.

## Test/Build Signals
Passing means the header exists, compiles with deprecation warnings disabled, and exposes enough declarations for `std::complex` and `std::sin`.
