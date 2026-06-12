# Research: sources/llvm-project/libcxx/test/std/utilities/variant/variant.variant/variant.assign/copy.verify.cpp

## Purpose
Negative test for LWG 3024, ensuring a variant containing a non-copy-constructible alternative has deleted copy construction and copy assignment.

## Important APIs/Data Structures
`std::variant`, `std::is_copy_constructible_v`, and expected-diagnostic annotations for the implicitly deleted copy constructor and copy assignment operator.

## Control Flow
`main` creates two default variants, then intentionally attempts copy construction and copy assignment that must be rejected by the compiler.

## Dependencies
Uses `<variant>` and `<type_traits>`. No test-support helper participates beyond lit's verify machinery.

## Integration Points
Runs as a libc++ `.verify.cpp` diagnostic test and checks that public type-trait behavior and compiler diagnostics match the intended deleted special members.

## Risks
Expected diagnostic wording is partly regex-based but still compiler-output-sensitive. A constraint implementation that SFINAEs instead of deleting could change the observed error surface.

## Test/Build Signals
C++17+ verify test; success means compilation fails at the annotated lines with the expected diagnostics.
