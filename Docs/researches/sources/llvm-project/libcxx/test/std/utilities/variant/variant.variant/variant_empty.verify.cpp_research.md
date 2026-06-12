# Research: sources/llvm-project/libcxx/test/std/utilities/variant/variant.variant/variant_empty.verify.cpp

## Purpose
Negative test ensuring `std::variant<>` with no alternatives is rejected.

## Important APIs/Data Structures
`std::variant<>` and expected diagnostic annotations.

## Control Flow
`main` declares an empty variant and expects a library static assertion failure.

## Dependencies
Uses `<variant>`, `test_macros.h`, and `variant_test_helpers.h`.

## Integration Points
Validates the core class template precondition that a variant must have at least one alternative.

## Risks
Expected diagnostic count and header location depend on how libc++ expresses the static assertion.

## Test/Build Signals
C++17+ `.verify.cpp`; success is an expected compile failure, not a runnable binary.
