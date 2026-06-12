# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/MathMissingParenthesesCheck.cpp

## Purpose
Implements a readability check that detects mixed-precedence mathematical or bitwise binary expressions without explicit parentheses and suggests adding them.

## Important APIs/Data Structures
`getPrecedence` maps selected binary operators to simplified precedence ranks. `addParentheses` recursively walks binary expressions, compares child and parent precedence, emits diagnostics, and creates insertion fix-its around subexpressions.

## Control Flow
`registerMatchers` selects non-assignment, non-comparison, non-logical binary operators with binary descendants, excluding cases already under another non-assignment/non-comparison binary parent. `check` invokes recursive processing from the matched root expression.

## Dependencies
Depends on clang AST matchers, binary operator APIs, `Lexer::getLocForEndOfToken`, source manager, and clang diagnostics.

## Integration Points
The check produces clang-tidy diagnostics and fix-its for source-spelled expressions. It is intentionally focused on selected arithmetic and bitwise operators, not all C/C++ precedence rules.

## Risks
The simplified precedence table omits many operators and may intentionally skip expressions outside its readability scope. Fix-its require valid end-token locations and can be unsafe in macro-expanded code if not filtered by traversal/source behavior.

## Test/Build Signals
Tests should cover addition/multiplication, bitwise operators, existing parentheses, assignment/comparison/logical exclusions, nested expressions, and fix-it locations.
