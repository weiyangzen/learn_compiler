# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/headers/ccomplex/complex.h.cc

## Purpose
Header conformance coverage that checks overload visibility, namespace exposure, deprecation state,
linkage, or defect-report behavior for the C/C++ numeric headers under the requested language mode.

## Important APIs/Data Structures
Primary standard-library surface: `std::complex`.
Direct header dependencies declared in the file: `<complex.h>`.

## Control Flow
The file is compile-only and relies on successful parsing/instantiation rather than a runtime
driver.
Failure behavior is part of the contract here: the test intentionally expects a diagnostic,
assertion, or warning when the library accepts an invalid call pattern or missing precondition.

## Dependencies
Standard headers in play: `<complex.h>`.
DejaGnu directives constrain how the test is consumed: `dg-options "-D_GLIBCXX_USE_DEPRECATED=0
-Wdeprecated"`; `dg-do compile`; `dg-bogus "deprecated" "C++17 deprecated <ccomplex> but not
<complex.h>"`.

## Integration Points
Interacts with the `std::complex` specialization family and, in several files, with adjacent library
facilities such as tuple-like access, literals, inserters/extractors, and C99 math interop.

## Risks
Complex-number coverage often depends on implementation-defined floating-point behavior, signed-zero
handling, extractor formatting, or C library interop, so platform-specific deviations are a
recurring risk.

## Test/Build Signals
Primary harness mode: compile-only checking.
Build gating and expectations: `dg-options "-D_GLIBCXX_USE_DEPRECATED=0 -Wdeprecated"`; `dg-bogus
"deprecated" "C++17 deprecated <ccomplex> but not <complex.h>"`.
