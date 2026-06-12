# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-typename-cxx98.cpp

## Purpose
C++98/C++03-specific test for `readability-redundant-typename`, proving the check respects older standard rules while still removing truly redundant `typename`.

## Important APIs/Data Structures
Uses templates and qualified names where `typename` may or may not be required under C++98 grammar.

## Control Flow
The run under C++98 and C++03 expects diagnostics/fixes only where the qualified type is not dependent and `typename` is redundant.

## Dependencies
Requires C++98/C++03 modes and `-fno-delayed-template-parsing`.

## Integration Points
Companion to the main redundant-typename test, pinning legacy-standard behavior.

## Risks
`typename` requirements differ in dependent contexts. Removing it incorrectly in older standards can make templates ill-formed.

## Test/Build Signals
Passing requires 3 diagnostics and 3 fix checks in both legacy standard modes.
