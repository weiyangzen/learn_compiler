# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseBoolLiteralsCheck.cpp

## Purpose
Implements `modernize-use-bool-literals`, replacing integer literals converted to `bool` with `true` or `false`.

## Important APIs/Data Structures
Uses matchers for `ImplicitCastExpr`, `IntegerLiteral`, optional `ExplicitCastExpr`, and `ConditionalOperator`.

## Control Flow
Matchers bind integer literals that flow into a boolean implicit destination, including conditional branches converted to bool. `check` skips instantiation-dependent literals, chooses the explicit cast range if present, observes `IgnoreMacros`, and replaces non-macro expressions with `true` or `false` based on the literal value.

## Dependencies
Depends on AST context/matchers and lexer source range support.

## Integration Points
Registered as `modernize-use-bool-literals`. Option `IgnoreMacros` defaults to true.

## Risks
Explicit cast replacement removes the cast expression, not just the literal, so source range accuracy matters. Templates and macros are intentionally conservative.

## Test/Build Signals
Tests should include zero/nonzero literals, explicit casts, conditional operators, templates, macro cases with option toggles, and C++ language gating.
