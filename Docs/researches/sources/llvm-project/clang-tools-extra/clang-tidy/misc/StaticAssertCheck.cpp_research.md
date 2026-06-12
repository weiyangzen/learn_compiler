# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/StaticAssertCheck.cpp

## Purpose
Implements a check that replaces `assert()` with `static_assert()` when the asserted condition is evaluatable at compile time.

## Important APIs/Data Structures
Matchers detect macro-expanded `assert` conditions represented by `if` statements or conditional operators, including `__builtin_expect`, always-false idioms, assertion messages, casts, and constexpr-only expressions. `getLastParenLoc` lexes raw source to find the closing parenthesis for fix-it insertion.

## Control Flow
`registerMatchers` builds condition matchers that exclude non-constexpr calls or variable references and template instantiations. `check` verifies the matched statement originates from the `assert` macro, ensures the condition is non-dependent and evaluatable, filters false/null macro edge cases, computes fix-its to replace `assert` with `static_assert`, remove message-combining operators, and insert a message when needed. C++17 message omission is respected.

## Dependencies
Uses clang AST matchers, lexer/source manager, compiler instance headers, matcher utilities for unevaluated context, and LLVM string utilities.

## Integration Points
Registered as `misc-static-assert`; supports C++11 or C11. Diagnostics include source rewrites for macro call sites.

## Risks
Macro expansion handling and raw lexing are delicate. Incorrect false/null macro filtering or parenthesis discovery can suppress valid fixes or create bad edits.

## Test/Build Signals
Tests should cover C and C++ modes, `assert(false)`, string-message idioms, `__builtin_expect`, non-constexpr code, macros named false/null, C++17 message rules, and fix-it ranges.
