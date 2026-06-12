# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantControlFlowCheck.cpp

## Purpose
Implements removal of redundant `return;` at the end of void functions and redundant `continue;` at the end of loop bodies.

## Important APIs/Data Structures
Defines a custom `AST_MATCHER_P(CompoundStmt, hasFinalStmt, ...)` to inspect the last statement. Diagnostic strings distinguish return and continue cases.

## Control Flow
`registerMatchers` adds one matcher for void `functionDecl` bodies ending in an empty `returnStmt`, and another for `for`, range-for, `while`, and `do` bodies ending in `continueStmt`. `check` obtains the bound statement, skips macro begins, computes a char range through the following semicolon and trailing whitespace/newline, and emits a removal fix-it.

## Dependencies
Uses AST matchers, matcher macros, `Lexer::findLocationAfterToken`, and clang source ranges.

## Integration Points
Registered as `readability-redundant-control-flow`. It relies on `TK_IgnoreUnlessSpelledInSource` from the header.

## Risks
Range calculation can remove too much if token locations are unusual. Compound-body-only matching intentionally misses single-statement loop bodies.

## Test/Build Signals
Tests should cover void functions, non-void functions, loop forms, macro statements, comments/whitespace after semicolons, and non-final control flow.
