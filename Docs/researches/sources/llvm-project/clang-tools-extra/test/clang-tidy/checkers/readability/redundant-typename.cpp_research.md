# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-typename.cpp

## Purpose
Main suite for `readability-redundant-typename`, removing unnecessary `typename` before non-dependent qualified types across multiple C++ standards.

## Important APIs/Data Structures
Uses templates, dependent and non-dependent nested types, aliases, macros spelling `typename` or whole declarations, C++17/C++20/C++23 standard suffixes, and delayed-template parsing disabled.

## Control Flow
Positive examples expect `typename` removal where semantic analysis proves it is redundant. Negative examples preserve required dependent-name disambiguation or macro-origin constructs.

## Dependencies
Depends on clang template semantics, standard-version rules, macro source tracking, and FileCheck suffixes for C++17/20/23 behavior.

## Integration Points
Central regression fixture for a syntax cleanup check whose legality depends on template dependence and language version.

## Risks
Removing `typename` from a dependent type can break compilation; failing to remove it from non-dependent types reduces usefulness. Macro cases can produce invalid fixes.

## Test/Build Signals
Passing requires 51 diagnostics and 49 fix checks across all configured standard runs.
