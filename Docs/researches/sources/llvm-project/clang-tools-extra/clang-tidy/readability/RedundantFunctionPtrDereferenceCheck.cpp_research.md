# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantFunctionPtrDereferenceCheck.cpp

## Purpose
Implements a check that removes redundant dereference operators applied to function pointers when function-to-pointer decay already occurs.

## Important APIs/Data Structures
The matcher uses `traverse(TK_AsIs)` on `unaryOperator(hasOperatorName("*"), has(implicitCastExpr(hasCastKind(CK_FunctionToPointerDecay))))`, binding the unary operator as `op`.

## Control Flow
`registerMatchers` registers the unary-operator pattern. `check` retrieves the bound `UnaryOperator`, diagnoses the operator location, and removes only the `*` token.

## Dependencies
Uses clang AST matchers, `UnaryOperator`, implicit cast kind matching, diagnostics, and fix-it removal.

## Integration Points
Registered by the readability module as `readability-redundant-function-ptr-dereference`.

## Risks
The matcher intentionally traverses as-is to see implicit cast nodes. The fix-it is token-level and assumes removing the operator alone preserves intended syntax.

## Test/Build Signals
Tests should cover repeated function pointer dereferences, ordinary pointer dereferences that must not match, and interaction with implicit function-to-pointer decay.
