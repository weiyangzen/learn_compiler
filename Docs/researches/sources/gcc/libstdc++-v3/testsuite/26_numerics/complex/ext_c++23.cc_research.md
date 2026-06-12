# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/complex/ext_c++23.cc

## Purpose
Behavioral coverage for `std::complex`, targeting constructor semantics, arithmetic/value
operations, literals, formatting, ABI shape, or standards defect fixes.

## Important APIs/Data Structures
Primary standard-library surface: `std::complex`, `std::proj`, `std::pow`, `std::acos`.
Entry/test functions present: `main`.
Assertion or feature macros used: `__STDCPP_FLOAT16_T__`, `__STDCPP_FLOAT32_T__`,
`__STDCPP_FLOAT64_T__`, `__STDCPP_FLOAT128_T__`, `__STDCPP_BFLOAT16_T__`.
Direct header dependencies declared in the file: `<stdfloat>`, `<complex>`.

## Control Flow
Runtime flow is minimal: `main` performs the check directly or calls a single focused helper before
returning success.

## Dependencies
Standard headers in play: `<stdfloat>`, `<complex>`.
DejaGnu directives constrain how the test is consumed: `dg-do link { target c++23`.

## Integration Points
Interacts with the `std::complex` specialization family and, in several files, with adjacent library
facilities such as tuple-like access, literals, inserters/extractors, and C99 math interop.

## Risks
Complex-number coverage often depends on implementation-defined floating-point behavior, signed-zero
handling, extractor formatting, or C library interop, so platform-specific deviations are a
recurring risk.

## Test/Build Signals
Primary harness mode: link-stage validation.
Build gating and expectations: `dg-do link { target c++23`.
