# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-lambda-parameter-list.cpp

## Purpose
Tests `readability-redundant-lambda-parameter-list`, which removes empty `()` from lambdas when the language standard allows the shorter spelling.

## Important APIs/Data Structures
Uses lambdas across C++11, C++14, C++17, C++20, and C++23, with macros for lambda bodies and parenthesis tokens, plus C++20 requires clauses.

## Control Flow
Multiple RUN lines assert different diagnostics/fixes by standard. Positive cases remove empty parameter lists; negative cases preserve lists needed for `mutable`, attributes, explicit return types, requires clauses, or macro safety.

## Dependencies
Depends on standard-specific lambda grammar, macro source ranges, and FileCheck suffixes `CXX20` and `CXX23`.

## Integration Points
Validates the check's language-version gates and source rewrite behavior for lambdas.

## Risks
Lambda syntax legality changes by standard. Removing `()` in a standard where later syntax depends on it can make code invalid.

## Test/Build Signals
Passing requires the three configured standard runs to match their suffix-specific diagnostics and fixes.
