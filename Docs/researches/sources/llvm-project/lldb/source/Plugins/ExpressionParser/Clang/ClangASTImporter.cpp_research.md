# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangASTImporter.cpp

## Purpose
`ClangASTImporter.cpp` implements LLDB's manager around Clang AST importing. It copies or fully deports declarations/types between AST contexts, tracks declaration origins for lazy completion, imports record layouts, completes C++/Objective-C types, maps namespaces, transfers metadata/module ownership, and works around debug-info/module mismatches.

## Important APIs and Data Structures
Important top-level APIs are `CopyType()`, `CopyDecl()`, `DeportType()`, `DeportDecl()`, `CanImport()`, `Import()`, `CompleteType()`, `CompleteTagDecl()`, `CompleteTagDeclWithOrigin()`, `CompleteObjCInterfaceDecl()`, `CompleteAndFetchChildren()`, `RequireCompleteType()`, `GetDeclMetadata()`, namespace-map methods, `ForgetDestination()`, and `ForgetSource()`. Internal structures include `DeclContextOverride`, `CompleteTagDeclsScope`, `ImportOffsetMap()`, `ExtractBaseOffsets()`, `ASTImporterDelegate`, `LayoutInfo`, and origin/context metadata.

## Control flow
Copy operations acquire or create an `ASTImporterDelegate` for the destination/source pair and perform minimal imports, optionally with a C++ module handler. Deport operations temporarily override function-local declaration contexts, install a listener that completes imported tag/interface declarations at scope exit, and then copy. Completion follows origin metadata back to the source AST, completes the source declaration, imports definitions and child decls, and clears external storage. Record layout requests first consume explicit cached layouts, then try importing layout from the origin AST. The delegate records imported origins, remaps module IDs, marks external storage for lazy completion, and handles forcefully completed types by searching for better definitions.

## Dependencies
The implementation depends on Clang `ASTImporter`, AST context/layout/declaration APIs, Sema lookup, LLDB `TypeSystemClang`, `ClangASTSource`, external AST callbacks, `ClangASTMetadata`, `ClangUtil`, modules, logging, and LLVM containers/errors.

## Integration points
This importer is used by expression parsing, scratch AST persistent declarations, type completion, Clang modules, debug-info external AST sources, and code generation layout callbacks. `ASTResultSynthesizer` uses `DeportDecl()` to register persistent declarations into the scratch AST.

## Risks
This is high-risk infrastructure. Origin cycles can cause recursion, stale AST contexts can leave dangling origins unless forgotten, minimal imports require external sources for completion, lambda imports are explicitly unsupported in one path, layout import must preserve field-offset order, and module/debug-info replacement must avoid tying module declarations back to broken debug-info declarations. Forcefully completed types may still lack real definitions.

## Test/build signals
Signals include expression tests involving imported C++ records/enums/templates, Objective-C interface completion, persistent declarations, C++ modules plus debug-info fallback, record layout correctness, namespace lookup, deletion of source/destination AST contexts, and verbose expression/AST logs for imports.
