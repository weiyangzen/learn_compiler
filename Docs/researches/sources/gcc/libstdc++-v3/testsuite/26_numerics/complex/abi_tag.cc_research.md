# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/complex/abi_tag.cc

## Purpose
Behavioral coverage for `std::complex`, targeting constructor semantics, arithmetic/value
operations, literals, formatting, ABI shape, or standards defect fixes.

## Important APIs/Data Structures
Primary standard-library surface: `std::complex`.
Direct header dependencies declared in the file: `<complex>`.

## Control Flow
The file is compile-only and relies on successful parsing/instantiation rather than a runtime
driver.

## Dependencies
Standard headers in play: `<complex>`.
DejaGnu directives constrain how the test is consumed: `dg-do compile { target c++11`; `dg-require-
normal-namespace ""`; `dg-final { scan-assembler "_ZNKSt7complexIfE4realB5cxx11Ev"`; `dg-final {
scan-assembler "_ZNKSt7complexIdE4realB5cxx11Ev"`; `dg-final { scan-assembler
"_ZNKSt7complexI\(e\|g\|u9__ieee128\)E4realB5cxx11Ev"`; `dg-final { scan-assembler
"_ZNKSt7complexIiE4realB5cxx11Ev"`; `dg-final { scan-assembler "_ZNKSt7complexIfE4imagB5cxx11Ev"`;
`dg-final { scan-assembler "_ZNKSt7complexIdE4imagB5cxx11Ev"`; `dg-final { scan-assembler
"_ZNKSt7complexI\(e\|g\|u9__ieee128\)E4imagB5cxx11Ev"`; `dg-final { scan-assembler
"_ZNKSt7complexIiE4imagB5cxx11Ev"`.

## Integration Points
Interacts with the `std::complex` specialization family and, in several files, with adjacent library
facilities such as tuple-like access, literals, inserters/extractors, and C99 math interop.

## Risks
Complex-number coverage often depends on implementation-defined floating-point behavior, signed-zero
handling, extractor formatting, or C library interop, so platform-specific deviations are a
recurring risk.

## Test/Build Signals
Primary harness mode: compile-only checking.
Build gating and expectations: `dg-do compile { target c++11`; `dg-require-normal-namespace ""`.
