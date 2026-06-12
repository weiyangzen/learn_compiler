# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/misplaced-array-index.cpp

## Purpose
Tests `readability-misplaced-array-index`, which flags commutative-looking array subscripts written as `index[array]` instead of `array[index]`.

## Important APIs/Data Structures
Uses arrays, string literals, pointers, and macro `ABC`. The key AST pattern is an array subscript expression whose base and index are swapped from conventional spelling.

## Control Flow
Positive cases expect warnings and fix-its that rewrite the subscript order. Negative cases avoid warnings where rewriting would be ambiguous or macro-sensitive.

## Dependencies
Depends on clang array subscript parsing, source range replacement, and the FileCheck fix verifier.

## Integration Points
Connects readability diagnostics to a small but precise source rewrite for subscript expressions.

## Risks
The C/C++ grammar allows `i[a]`, but rewriting through macros or unusual pointer expressions can change token spelling or fail. The test guards both diagnostics and fixes.

## Test/Build Signals
Passing requires 5 warnings and 5 fix checks.
