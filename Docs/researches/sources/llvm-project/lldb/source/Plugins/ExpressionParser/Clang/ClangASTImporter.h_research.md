# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangASTImporter.h

## Purpose
`ClangASTImporter.h` declares LLDB's central AST import manager for Clang type systems. It abstracts copying/deporting declarations and types across AST contexts while recording enough origin, layout, namespace, and metadata information to lazily complete imported AST nodes.

## Important APIs and Data Structures
Public APIs cover copy/deport operations, record layout storage/import, importability checks, type/declaration completion, origin setting, metadata lookup, namespace map registration/building, map completers, and forgetting source/destination contexts. Key structures are `LayoutInfo`, `NamespaceMap`, `MapCompleter`, `DeclOrigin`, `NewDeclListener`, `ASTImporterDelegate`, `CxxModuleScope`, `ASTContextMetadata`, and tagged decl wrappers `DeclFromParser`/`DeclFromUser`.

## Control flow
The class caches one `ASTImporterDelegate` per destination/source AST pair. Imported declarations receive origin metadata in destination-context metadata. Later completion requests use that origin to import definitions or children. Namespace maps can be completed externally, and record layouts can be supplied or imported from origin records. Forget methods prune delegates and origins when contexts are no longer valid.

## Dependencies
The header depends on Clang AST/importer/file-manager APIs, LLDB file system, compiler declaration contexts, `TypeSystemClang`, `ClangASTMetadata`, `CxxModuleHandler`, and LLVM dense maps.

## Integration points
Expression parsing, persistent variables, scratch AST management, debug-info AST sources, and Clang module integration all depend on this importer. The importer delegate subclasses Clang's `ASTImporter` to intercept import decisions and notification points.

## Risks
The API mixes raw Clang pointers, shared importer delegates, and AST context lifetimes, so callers must call forget methods when contexts go away. Minimal import mode assumes external sources are installed in destination contexts. Incorrect origin or layout metadata can break type completion and code generation.

## Test/build signals
Signals include compiling against Clang importer APIs, record layout callback tests, namespace lookup tests, persistent declaration tests, AST-context lifetime tests, and C++ module/debug-info import tests.
