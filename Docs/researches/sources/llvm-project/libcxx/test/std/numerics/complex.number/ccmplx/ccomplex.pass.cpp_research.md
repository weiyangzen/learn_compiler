# Research: sources/llvm-project/libcxx/test/std/numerics/complex.number/ccmplx/ccomplex.pass.cpp

## Purpose
This test verifies that libc++ still provides `<ccomplex>` as an extension, even though the header was deprecated in C++17 and removed in C++20.

## Important APIs/Data Structures
The test includes `<ccomplex>` and constructs `std::complex<double>`. This is enough to verify that the legacy header exposes the C++ complex type.

## Control Flow
`main()` default-constructs a `std::complex<double>`, casts it to void to suppress unused warnings, and returns success.

## Dependencies
The file includes `<ccomplex>` and `test_macros.h`. It adds `_LIBCPP_DISABLE_DEPRECATION_WARNINGS` through lit compile flags.

## Integration Points
This is a libc++ extension compatibility test for legacy complex headers. It checks include-level compatibility rather than complex arithmetic behavior.

## Risks
The test is intentionally libc++-specific because modern standard modes no longer require `<ccomplex>`. It cannot detect missing individual complex operations.

## Test/Build Signals
Passing means `<ccomplex>` is still present, compiles with warnings disabled, and makes `std::complex` available.
