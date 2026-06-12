# Research: sources/llvm-project/clang-tools-extra/clangd/DumpAST.h

## Purpose
Declares clangd's AST serialization entry point for the `textDocument/ast` LSP extension.

## Important APIs and Data Structures
The sole API is `ASTNode dumpAST(const DynTypedNode &, const syntax::TokenBuffer &, const ASTContext &)`. It returns the protocol-level `ASTNode` tree built from a clang `DynTypedNode`.

## Control Flow
Callers pass a selected AST node, token buffer, and AST context. The implementation walks the node and returns a presentable semantic AST tree without deserializing the preamble for translation-unit nodes.

## Dependencies
Depends on `Protocol.h`, clang `ASTContext`, `DynTypedNode`, and syntax token buffering.

## Integration Points
Used by clangd's AST-dump LSP extension and tooling/debug UI that wants a concise semantic AST rather than raw `-ast-dump` output.

## Risks
Only nodes supported by the implementation produce useful output. The API depends on token/source ranges being available and mapped to spelled tokens.

## Test and Build Signals
Build signals come from protocol `ASTNode` shape or clang AST API changes. Tests should cover declarations, statements, type locations, nested name specifiers, and translation-unit use.
