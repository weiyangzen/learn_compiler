# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/SimplifyBooleanExprCheck.cpp

## Purpose
Implements a broad boolean simplification check for expressions involving boolean literals, constant-condition `if` statements, boolean ternaries, conditional returns/assignments, and DeMorgan transformations.

## Important APIs/Data Structures
Important helpers include `getText`, `negatedOperator`, `asBool`, `needsNullPtrComparison`, `needsZeroComparison`, `needsStaticCast`, `replacementExpression`, and `containsDiscardedTokens`. The nested `SimplifyBooleanExprCheck::Visitor` is a `RecursiveASTVisitor` that maintains a statement stack and performs most structural detection. Options are `IgnoreMacros`, `ChainedConditionalReturn`, `ChainedConditionalAssignment`, `SimplifyDeMorgan`, and `SimplifyDeMorganRelaxed`.

## Control Flow
The check registers a `translationUnitDecl` matcher and then manually traverses the whole AST with `Visitor`. The visitor reports binary boolean-literal operators, simplifies `if (true/false)`, turns `if/else return true/false` into direct returns, turns boolean assignments into direct assignments, simplifies ternary `?:` boolean literals, and recognizes compound `if` followed by trailing return. For DeMorgan cases, it detects negated logical expressions and builds a set of fix-its that remove or insert `!`, flip `&&`/`||`, negate comparisons, and adjust parentheses.

## Dependencies
Uses AST source text extraction, `RecursiveASTVisitor`, lexer range conversion, diagnostic/fix-it APIs, binary/unary operator APIs, and clang AST context/source manager services.

## Integration Points
Registered as `readability-simplify-boolean-expr`; declared by `SimplifyBooleanExprCheck.h`.

## Risks
This check performs many source-level rewrites, so macro filtering, discarded-token detection, parentheses preservation, pointer/integer-to-bool comparison handling, and static casts are important safety gates. DeMorgan fix generation is especially sensitive to operator precedence and macro token locations. The implementation also avoids some chained return/assignment simplifications unless options permit them.

## Test/Build Signals
Tests should cover all boolean binary operators with literals, constant `if`, `if/else` return and assignment forms, ternary forms, compound trailing returns, macro filtering, pointer and integer conversion cases, static-cast cases, discarded preprocessor tokens, and both strict and relaxed DeMorgan modes.
