# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UnaryStaticAssertCheck.cpp

## Purpose
Implements `modernize-unary-static-assert`, replacing `static_assert(expr, "")` with unary `static_assert(expr)`.

## Important APIs/Data Structures
Uses `StaticAssertDecl` and `StringLiteral` extracted from `StaticAssertDecl::getMessage`.

## Control Flow
The matcher binds all static assertions. `check` verifies the message is an empty string literal and that neither the assertion location nor message location is a macro. It then removes the string literal source range.

## Dependencies
Depends on AST matchers and the static assertion AST node.

## Integration Points
Registered as `modernize-unary-static-assert` and enabled for C++17 and later.

## Risks
The removal range must leave the comma/parentheses in valid form; tests need to verify clang’s source range for the message includes appropriate punctuation or that diagnostics infrastructure handles it as intended. Macro cases are skipped.

## Test/Build Signals
Tests should include empty and non-empty messages, macro assertions, macro messages, and C++17 language gating.
