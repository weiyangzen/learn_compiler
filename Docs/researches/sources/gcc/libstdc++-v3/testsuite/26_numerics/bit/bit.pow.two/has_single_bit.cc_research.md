# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/bit/bit.pow.two/has_single_bit.cc

## Purpose
Coverage for C++20/C++23 bit utilities, checking value semantics, feature macros, and corner cases
around representability and bit-width sensitive operations.

## Important APIs/Data Structures
Primary standard-library surface: `std::has_single_bit`.
Locally declared helper types: `X`, `E`.
Entry/test functions present: `test`.
Assertion or feature macros used: `static_assert`.
Direct header dependencies declared in the file: `<bit>`, `<limits>`, `<cstddef>`.

## Control Flow
The file is compile-time driven; 74 `static_assert` check(s) force the compiler to validate the
contract without requiring execution.

## Dependencies
Standard headers in play: `<bit>`, `<limits>`, `<cstddef>`.
DejaGnu directives constrain how the test is consumed: `dg-do compile { target c++20`.

## Integration Points
Integrates with the libstdc++ testsuite harness as a narrow contract check for the standard-library
facility named by the file path.

## Risks
The main regression risk is accidental broadening or narrowing of the tested overload set, which
this file catches through small but targeted inputs and compile-mode constraints.

## Test/Build Signals
Primary harness mode: compile-only checking.
Build gating and expectations: `dg-do compile { target c++20`.
Compile-time success also matters: `static_assert` expressions encode the expected type/value
contract directly into the translation unit.
