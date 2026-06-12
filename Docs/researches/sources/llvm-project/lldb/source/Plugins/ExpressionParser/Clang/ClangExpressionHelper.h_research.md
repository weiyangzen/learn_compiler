# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangExpressionHelper.h

## Purpose

`ClangExpressionHelper.h` declares the Clang-specific expression type-system helper interface. It gives `ClangExpressionParser` a uniform way to access declaration lookup, optional AST transformation, and persistent declaration commit behavior for Clang-backed expressions.

## Important APIs and Data Structures

- `ClangExpressionHelper` inherits from `llvm::RTTIExtends<ClangExpressionHelper, ExpressionTypeSystemHelper>`.
- `DeclMap()` returns the `ClangExpressionDeclMap` used for external lookup, variable mapping, and materialization, or null for self-contained expressions.
- `ASTTransformer(ASTConsumer *passthrough)` returns an optional AST consumer that can inspect or rewrite ASTs before forwarding them to code generation.
- `CommitPersistentDecls()` is a hook for committing persistent declarations after a successful parse.
- Static `ID` supports LLVM-style RTTI.

## Control flow

Concrete expression objects provide a helper. During parse, `ClangExpressionParser` downcasts the generic type-system helper to this type, obtains the AST transformer, installs the decl map into Clang Sema and AST context if present, and calls `CommitPersistentDecls` only when parsing completes without errors.

## Dependencies

The header depends on `ExpressionTypeSystemHelper`, LLDB forward/private declarations, Clang `ASTConsumer`, and the forward declaration of `ClangExpressionDeclMap`.

## Integration points

`ClangUserExpression` and related Clang expression types provide concrete implementations. `ClangExpressionParser` consumes this interface directly. `ClangExpressionDeclMap`, AST result synthesizers, and code generation are connected through the returned decl map and transformer.

## Risks

`DeclMap()` may legally return null, so parser code must handle self-contained expressions. `ASTTransformer` must preserve forwarding to the code generator when it wraps the consumer; otherwise parsed declarations may not produce IR. `CommitPersistentDecls` should only run after successful parse because it makes parser-discovered declarations visible to later expressions.

## Test/Build Signals

Build signals include LLVM RTTI compatibility and concrete helper overrides satisfying the pure virtual methods. Runtime signals include successful downcast in `ClangExpressionParser`, AST consumer forwarding, external declaration lookup when a decl map is present, and persistent declarations appearing only after successful parse.
