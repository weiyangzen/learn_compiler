# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantParenthesesCheck.cpp

## Purpose
Implements detection of redundant parentheses around simple expressions such as literals, decl refs, member expressions, nested parens, and calls.

## Important APIs/Data Structures
Defines custom matchers `subExpr` for `ParenExpr` and `isInMacro`. Option `AllowedDecls` defaults to `std::max;std::min` and is parsed/serialized through options utilities.

## Control Flow
`registerMatchers` builds a simple-expression matcher and binds `parenExpr` nodes whose subexpression is safe to unparen, excluding macros and `sizeof`/type trait parent expressions. `check` diagnoses the left paren and removes both paren tokens.

## Dependencies
Uses local matchers/options utilities, clang expression AST classes, AST matchers/macros, and basic language options.

## Integration Points
Registered as `readability-redundant-parentheses`. The allowed-declaration regex list lets users suppress common intentional call-parentheses cases.

## Risks
Parentheses can affect parsing, macro expansion, or readability conventions. The matcher is intentionally conservative and must avoid removing `sizeof(...)` or allowed decl wrappers.

## Test/Build Signals
Tests should cover literals, nested parens, calls, allowed decls, macros, `sizeof`, C99/C++ support, and option serialization.
