# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/NameSearchContext.h

## Purpose
This header defines `NameSearchContext`, a per-lookup container used by LLDB's Clang expression infrastructure. It carries the searched declaration name, target declaration context, result vector, namespace map, and helper APIs for adding declarations discovered during lookup.

## Important APIs/data structures
`NameSearchContext` stores `TypeSystemClang &m_clang_ts`, a reference to `llvm::SmallVectorImpl<clang::NamedDecl *> &m_decls`, a `ClangASTImporter::NamespaceMapSP`, `clang::DeclarationName m_decl_name`, `const clang::DeclContext *m_decl_context`, and a `llvm::SmallSet<CompilerType, 5> m_function_types`. It also exposes booleans recording whether variables, local variable namespaces, or types were found. Public methods create or append variable, function, generic function, type, lookup-result, and named declarations.

## Control flow
The constructor initializes the type system, output declaration vector, a fresh namespace map, the searched name, and target declaration context. The header only defines construction and a private `GetASTContext` accessor; declaration-building control flow lives in the `.cpp`.

## Dependencies
The header depends on LLDB's `ClangASTImporter`, `TypeSystemClang`, and `CompilerType`, plus LLVM's `SmallSet` and Clang declaration/name types available through included LLDB Clang headers.

## Integration points
Instances are created by Clang AST source/name lookup code to accumulate declarations for a single lookup request. The shared namespace map links discovered namespaces back to modules, while `m_decls` is the output consumed by Clang semantic lookup.

## Risks
The struct exposes its state publicly, so callers can mutate lookup flags and declaration vectors directly. Because `m_decls` is a reference owned elsewhere, lifetime must outlive the context. The constructor comment says the searched name is always an identifier, but implementation code handles operator declaration names too.

## Test/build signals
Build validation requires compatibility with LLDB Clang type-system headers and Clang AST declarations. Tests should exercise construction with a caller-owned declaration vector, namespace map initialization, and all declaration helper APIs implemented in the companion `.cpp`.
