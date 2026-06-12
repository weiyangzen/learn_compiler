# Research: sources/llvm-project/libcxx/test/std/utilities/variant/variant.variant/variant_reference.verify.cpp

## Purpose
Negative test ensuring reference alternatives are rejected by `std::variant`.

## Important APIs/Data Structures
`std::variant<int, int&>`, `std::variant<int, const int&>`, `std::variant<int, int&&>`, and expected diagnostics.

## Control Flow
`main` declares each invalid variant form and verify mode matches static-assert errors and requested-here notes.

## Dependencies
Uses `<variant>`, `test_macros.h`, and `variant_test_helpers.h`.

## Integration Points
Pins libc++'s enforcement of the standard prohibition on reference alternatives.

## Risks
If diagnostics are refactored, the test can fail even when semantic rejection still occurs.

## Test/Build Signals
C++17+ `.verify.cpp`; success requires the annotated declarations to fail compilation.
