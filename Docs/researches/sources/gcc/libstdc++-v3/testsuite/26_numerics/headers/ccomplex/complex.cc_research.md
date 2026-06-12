# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/headers/ccomplex/complex.cc

## Purpose
Header conformance coverage that checks overload visibility, namespace exposure, deprecation state,
linkage, or defect-report behavior for the C/C++ numeric headers under the requested language mode.

## Important APIs/Data Structures
Primary standard-library surface: `std::complex`.
Direct header dependencies declared in the file: `<ccomplex>`.

## Control Flow
The file is compile-only and relies on successful parsing/instantiation rather than a runtime
driver.
Failure behavior is part of the contract here: the test intentionally expects a diagnostic,
assertion, or warning when the library accepts an invalid call pattern or missing precondition.

## Dependencies
Standard headers in play: `<ccomplex>`.
DejaGnu directives constrain how the test is consumed: `dg-options "-D_GLIBCXX_USE_DEPRECATED=0
-Wdeprecated"`; `dg-do compile`; `dg-error "ISO C.. 2011" "" { target c++98_only`; `dg-warning
"deprecated" "" { target c++17_only`; `dg-error "not a standard header" "" { target c++20`.

## Integration Points
Interacts with the `std::complex` specialization family and, in several files, with adjacent library
facilities such as tuple-like access, literals, inserters/extractors, and C99 math interop.

## Risks
Complex-number coverage often depends on implementation-defined floating-point behavior, signed-zero
handling, extractor formatting, or C library interop, so platform-specific deviations are a
recurring risk.

## Test/Build Signals
Primary harness mode: compile-only checking.
Build gating and expectations: `dg-options "-D_GLIBCXX_USE_DEPRECATED=0 -Wdeprecated"`; `dg-error
"ISO C.. 2011" "" { target c++98_only`; `dg-warning "deprecated" "" { target c++17_only`; `dg-error
"not a standard header" "" { target c++20`.
