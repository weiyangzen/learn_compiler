# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/tweaks/SwapBinaryOperands.cpp

## Purpose

Implements a refactor that swaps operands of a supported binary operator while preserving semantics through operator inversion where needed.

## Important APIs and Data Structures

`SwapBinaryOperands`, `isOpSwappable()`, selected `BinaryOperator`, source ranges, and replacement construction are central.

## Control Flow

`prepare()` accepts selections on swappable binary operators. `apply()` extracts source code for left and right operands, maps comparison operators such as `<` to `>`, and emits replacements for both operands and the operator token.

## Dependencies

Depends on clang AST expressions, operation kinds, clangd source range helpers, parsed AST, logger, and tooling replacements.

## Integration Points

Registered as a visible refactor tweak for editor code actions.

## Risks

Risks include macro ranges, comments/trivia around operands, overloaded operators with non-symmetric semantics, and source extraction failures for complex expressions.

## Test and Build Signals

Signals are tweak tests for arithmetic, equality, relational inversion, rejected operators, parentheses, macro cases, and formatting after replacement.
