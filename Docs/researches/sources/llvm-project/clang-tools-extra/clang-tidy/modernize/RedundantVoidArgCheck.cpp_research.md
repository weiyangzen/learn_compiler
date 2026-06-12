# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/RedundantVoidArgCheck.cpp

## Purpose
Implements `modernize-redundant-void-arg`, removing redundant `void` from empty parameter lists in supported C++ and C23 contexts.

## Important APIs/Data Structures
Uses `FunctionTypeLoc`, `LambdaExpr`, `Token`, and `utils::lexer::findNextTokenSkippingComments`.

## Control Flow
In C++, matchers cover function type locations except `extern "C"` function declarations and also lambda call operators. In C, the matcher covers all function type locations. `check` obtains the relevant `FunctionTypeLoc`, ignores non-empty parameter lists, finds the first token after `(`, verifies it is raw identifier `void`, and removes that token.

## Dependencies
Depends on AST matchers and `../utils/LexerUtils.h`.

## Integration Points
Registered as `modernize-redundant-void-arg`. Traversal is `TK_IgnoreUnlessSpelledInSource` to avoid implicit AST artifacts.

## Risks
The fix removes only the `void` token, relying on punctuation already being correct. `extern "C"` is intentionally excluded in C++ because `void` carries C prototype semantics.

## Test/Build Signals
Tests should include free functions, member functions, constructors/destructors, function pointers, typedefs, lambdas, comments between parentheses, C23 mode, and C++ `extern "C"` exclusions.
