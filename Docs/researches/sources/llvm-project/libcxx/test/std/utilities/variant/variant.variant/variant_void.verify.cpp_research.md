# Research: sources/llvm-project/libcxx/test/std/utilities/variant/variant.variant/variant_void.verify.cpp

## Purpose
Negative test ensuring `void` and cv-qualified `void` alternatives are rejected by `std::variant`.

## Important APIs/Data Structures
`std::variant<int, void>`, `std::variant<int, const void>`, `std::variant<const volatile void, int>`, and expected diagnostics.

## Control Flow
`main` declares invalid variants and relies on verify annotations for static assertion failures.

## Dependencies
Uses `<variant>`, `<type_traits>`, `<string>`, `<cassert>`, `test_macros.h`, `variant_test_helpers.h`, and `test_convertible.h`.

## Integration Points
Covers another forbidden alternative category in libc++'s variant class-template validation.

## Risks
Diagnostic wording and count may shift when implementation constraints are reorganized.

## Test/Build Signals
C++17+ `.verify.cpp`; success means compilation fails exactly as expected.
