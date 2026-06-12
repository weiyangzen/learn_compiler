# Research: sources/llvm-project/libcxx/test/std/utilities/variant/variant.variant/variant_array.verify.cpp

## Purpose
Negative test ensuring `std::variant` rejects array alternatives.

## Important APIs/Data Structures
`std::variant` instantiated with `int[]`, `int[42]`, and multidimensional incomplete array forms, plus expected diagnostic annotations.

## Control Flow
`main` intentionally declares invalid variants and relies on verify-mode expected errors and notes.

## Dependencies
Uses `<variant>`, `<type_traits>`, `<string>`, `<cassert>`, `test_macros.h`, `variant_test_helpers.h`, and `test_convertible.h`, though the key behavior is variant instantiation.

## Integration Points
Checks libc++'s static assertions for forbidden variant alternative categories.

## Risks
Diagnostic count and location are implementation-sensitive because the test expects static assertion failures in the variant header.

## Test/Build Signals
C++17+ `.verify.cpp`; success is expected compilation failure at all annotated invalid declarations.
