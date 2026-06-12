# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/FixItHintUtils.h

## Purpose
`FixItHintUtils.h` declares reusable fix-it construction helpers for clang-tidy checks that need to alter variable declarations or expression text.

## Important APIs/data structures
- `changeVarDeclToReference(const VarDecl &, ASTContext &)` creates an insertion hint for `&`.
- `QualifierPolicy` selects left or right qualifier spelling.
- `QualifierTarget` distinguishes qualifying a pointer value from qualifying its pointee.
- `addQualifierToVarDecl()` returns an optional fix-it for adding a qualifier to a declaration.
- `formatDereference()` and `areParensNeededForStatement()` support safe expression rewrite text.

## Control flow
The header only declares the public surface. Callers choose a policy and target, call into the implementation, and must account for optional failure where source locations or type spelling cannot be safely rewritten.

## Dependencies
It exposes Clang AST declarations, `ASTContext`, `Qualifiers::TQ`, `FixItHint`, and `std::optional`. It is implemented by `FixItHintUtils.cpp`.

## Integration points
The header is part of `clang-tidy/utils` and is intended for checks that produce diagnostics with automatic fixes. It is included by `FormatStringConverter.cpp` and can be included by independent checks without taking ownership of lexer details.

## Risks
The API operates on written source and does not promise success for macro-generated code or declarations with complex shared spelling. Consumers must not assume a returned fix-it always exists.

## Test/build signals
Compilation validates the declarations against Clang AST and diagnostic types. Behavioral coverage should come from checks that include this header and assert exact fix-it locations for references, qualifiers, and expression dereferences.
