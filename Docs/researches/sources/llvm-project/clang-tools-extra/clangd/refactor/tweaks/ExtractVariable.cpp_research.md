# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/tweaks/ExtractVariable.cpp

## Purpose
Implements the `ExtractVariable` tweak, extracting a selected expression into a new local variable named `placeholder`.

## Important APIs/data structures
- `ExtractionContext` records the target expression, type, insertion statement, referenced declarations, and replacement-generation helpers.
- `ParsedBinaryOperator` abstracts built-in and overloaded associative binary operators for partial subexpression extraction.
- Helpers include `computeReferencedDecls`, `computeVariableType`, `getBinaryOperatorRange`, `eligibleForExtraction`, and `computeExtractedExpr`.

## Control flow
`prepare` requires a non-empty selection, finds an eligible expression or containing call expression, creates an `ExtractionContext`, computes the nearest safe insertion point before a statement in a compound statement, and rejects out-of-scope references or invalid variable types. `apply` computes the extraction range, inserts a variable declaration before the insertion point, and replaces the original expression with the variable name. If the extracted expression is already a statement, it reuses the existing semicolon and removes the original expression text.

## Dependencies
Depends on clangd AST/source/selection/tweak utilities, Clang expression/statement/lambda AST APIs, recursive AST visitor, source manager and lang options, and tooling replacements.

## Integration points
Registered as a refactor action. It shares selection-tree assumptions with other extraction tweaks and returns a main-file edit for formatting by the caller.

## Risks
Generated variable name is fixed and may collide. The insertion-point computation is conservative but has documented gaps for labels, switch/case, fold expressions, and loop semantics. Associative binary extraction adjusts source ranges without excluding unselected operands from reference analysis. Macro boundaries and pseudo-object Objective-C properties are carefully constrained but still source-range sensitive.

## Test/build signals
Tests should cover non-empty selection gating, function-call extraction from callee selection, associative binary subexpressions, lambda captures, Objective-C property getters/setters, scope escape rejection, expression statements, assignment/RHS rejection, and macro-boundary behavior.
