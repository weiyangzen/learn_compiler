# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseUncaughtExceptionsCheck.cpp

## Purpose
Implements replacement guidance for deprecated `std::uncaught_exception` in C++17 code.

## Important APIs/Data Structures
Important matchers bind using declarations, decl references, direct calls, and calls inside initializer lists. The check uses source text to decide where to insert the plural `s`.

## Control Flow
`registerMatchers` distinguishes warning-only references from fixable calls. `check` selects the matched node, emits a deprecation diagnostic, skips macro fix-its, inserts `s` for ordinary calls/usings, and rewrites initializer-list calls to `std::uncaught_exceptions() > 0` to avoid narrowing.

## Dependencies
Depends on AST matchers and `Lexer::getSourceText`.

## Integration Points
Integrated as a C++17 modernize check.

## Risks
Risks include macro-expanded expressions, aliasing through function pointers, and source-text assumptions around call spelling.

## Test/Build Signals
Tests should cover using declarations, direct calls, decl refs, initializer lists, macros, and qualified/unqualified spellings.
