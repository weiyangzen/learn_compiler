# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/InefficientStringConcatenationCheck.cpp

## Purpose
Implements `performance-inefficient-string-concatenation`, warning on nested `operator+` string concatenations that create unnecessary temporaries.

## Important APIs/Data Structures
Important APIs include option `StrictMode`, `BasicStringType` matcher, `BasicStringPlusOperator`, assignment operator matching for self-concatenation, and bound `lhsStr`/`plusOperator` nodes.

## Control Flow
The matcher finds nested `std::basic_string` plus operations and assignments involving the same string. In non-strict mode it limits diagnostics to loop ancestors; strict mode diagnoses anywhere. `check` reports at the LHS string or plus operator.

## Dependencies
Depends on AST matchers and clang-tidy option storage.

## Integration Points
Integrated as a C++ performance check with configurable strictness.

## Risks
Risks include false positives for intentionally temporary expressions, limited string-type matching to `std::basic_string`, and no fix-it despite suggesting `+=` or `append`.

## Test/Build Signals
Tests should cover loops vs strict mode, assignment and expression forms, nested plus depth, non-string plus, and option serialization.
