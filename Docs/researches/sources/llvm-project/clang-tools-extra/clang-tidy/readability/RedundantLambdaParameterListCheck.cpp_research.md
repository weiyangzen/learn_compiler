# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantLambdaParameterListCheck.cpp

## Purpose
Implements removal of redundant empty lambda parameter lists, turning forms like `[]() {}` into `[] {}` when syntax permits.

## Important APIs/Data Structures
Defines matcher `hasRedundantParens` for `LambdaExpr`, checking explicit parameters, zero parameters, and no trailing requires clause. Uses `FunctionTypeLoc` to access parenthesis locations.

## Control Flow
`registerMatchers` binds matching lambda expressions. `check` validates lparen/rparen locations, confirms the parentheses are truly empty by token scan, rejects lambdas followed by attributes, rejects non-C++23 cases where the next token is not `{`, and removes both paren tokens.

## Dependencies
Uses local lexer utilities, lambda AST nodes, token kinds, and clang source locations.

## Integration Points
Registered as `readability-redundant-lambda-parameter-list`; declared in the paired header.

## Risks
Syntax differs by language standard, especially attributes and C++23 lambda grammar. The check avoids `(void)` and trailing requires clauses. Macro handling is implicit through invalid or token-location failures.

## Test/Build Signals
Tests should cover empty `()`, `(void)`, attributes after `()`, mutable/constexpr/noexcept cases, trailing requires clauses, and C++11 versus C++23 behavior.
