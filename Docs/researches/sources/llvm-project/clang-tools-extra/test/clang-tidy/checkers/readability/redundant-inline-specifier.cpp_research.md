# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-inline-specifier.cpp

## Purpose
Tests `readability-redundant-inline-specifier`, detecting `inline` on functions that are already implicitly inline, such as deleted, constexpr, template, and in-class functions.

## Important APIs/Data Structures
Uses templates, explicit specializations, deleted functions, `constexpr`, static functions, namespace scopes, classes, lambdas, and macros defining or spelling `inline`.

## Control Flow
The default and `STRICT` runs differ in how aggressively they flag template and internal-linkage cases. Expected fixes remove only the redundant `inline` token while preserving other specifiers.

## Dependencies
Requires C++17-or-later mode, clang function declaration semantics, and option `StrictMode`.

## Integration Points
Covers the check's semantic classification and token-level removal across free functions, member functions, and macro-adjacent cases.

## Risks
Removing `inline` where it affects ODR/linkage would be a behavioral regression. Token removal also must preserve spacing between remaining specifiers.

## Test/Build Signals
Passing requires both default and `STRICT` suffix diagnostics/fixes to match.
