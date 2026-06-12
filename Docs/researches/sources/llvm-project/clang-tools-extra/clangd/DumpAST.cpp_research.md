# Research: sources/llvm-project/clang-tools-extra/clangd/DumpAST.cpp

## Purpose
Serializes selected clang AST nodes into clangd `ASTNode` trees optimized for editor presentation, while preserving raw clang details in an `arcana` field.

## Important APIs and Data Structures
The internal `DumpVisitor` subclasses `RecursiveASTVisitor`. It maintains an `ASTNode` stack, fills each node with `role`, `kind`, `detail`, optional source `range`, and `arcana`, and has overloads for declarations, statements, type locations, template arguments, nested name specifiers, constructor initializers, attributes, base specifiers, and concepts.

## Control Flow
`dumpAST()` dispatches the input `DynTypedNode` to the matching traversal method. `DumpVisitor` creates a new `ASTNode` before visiting a supported node, recursively traverses children, then pops the stack. Ranges are translated from expanded to spelled tokens through `syntax::TokenBuffer`.

## Dependencies
Uses clang AST traits, recursive visitor, expression/type APIs, pretty printing, `TextNodeDumper`, syntax tokens, clangd `Protocol` and `SourceCode`, and logging.

## Integration Points
Backs the clangd AST-dump extension and likely interacts with selection-tree callers that provide `DynTypedNode`s.

## Risks
Range generation fails for invalid/macro-unmappable source ranges. `RecursiveASTVisitor` requires non-const nodes, so implementation const-casts from `DynTypedNode`. Unsupported node kinds are logged and return an empty/root-only result.

## Test and Build Signals
Tests should cover node kind/detail strings, ranges for spelled tokens, skipped injected class names, qualified type handling, opaque/pseudo-object expressions, and unsupported-node logging.
