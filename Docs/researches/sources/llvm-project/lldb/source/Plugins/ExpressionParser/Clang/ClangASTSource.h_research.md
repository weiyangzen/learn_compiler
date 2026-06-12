# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangASTSource.h

## Purpose

`ClangASTSource.h` declares the external AST source that lets Clang expression parsing query LLDB debug information, modules, runtime vendors, and importer state for declarations and type layouts that are not present in the expression text.

## Important APIs and Data Structures

- `ClangASTSource` inherits from `clang::ExternalASTSource` and `ClangASTImporter::MapCompleter`.
- External-source overrides include `FindExternalVisibleDeclsByName`, `FindExternalLexicalDecls`, `layoutRecordType`, `CompleteType(TagDecl *)`, `CompleteType(ObjCInterfaceDecl *)`, and `StartTranslationUnit`.
- `CompleteNamespaceMap` implements namespace-map completion for `ClangASTImporter`.
- `FindExternalVisibleDecls(NameSearchContext &)`, `AddNamespace`, `CopyDecl`, `GetDeclOrigin`, `GuardedCopyType`, and `IgnoreName` expose lookup/import helpers to subclasses and collaborating code.
- `ClangASTSourceProxy` forwards external-source calls to a non-owning original instance so Clang AST contexts can hold an intrusive external source without owning the real state.
- State members track the target, parser AST context, `TypeSystemClang`, file manager, importer, lookup enable flag, active lexical decls, and active lookup names.

## Control flow

Clients construct the source with a target and importer, then call `InstallASTContext` once a parser `TypeSystemClang` exists. Clang uses the proxy or source through `ExternalASTSource` callbacks while parsing. Name lookup callbacks create or fill `NameSearchContext` results, type completion callbacks import or locate complete origins, and namespace-map callbacks let the importer lazily populate nested namespace mappings.

The header separates base debug-info/module/runtime lookup from expression-specific lookup. The base class handles types, namespaces, Objective-C declarations, and record layout; `ClangExpressionDeclMap` overrides visible lookup to add locals, globals, persistent variables, registers, and functions before delegating back.

## Dependencies

The declaration depends on Clang `ExternalASTSource`, identifiers, declaration contexts, dense maps, LLDB `Target`, `CompilerType`, `ClangASTImporter`, and `NameSearchContext`. It forward-integrates with `TypeSystemClang`, `ClangModulesDeclVendor`, `ModuleSP`, and `CompilerDeclContext`.

## Integration points

`ClangExpressionParser` installs a proxy from `CreateProxy` into Clang's AST and Sema. `ClangASTImporter` calls `CompleteNamespaceMap` and owns most declaration/type copying. `NameSearchContext` is a friend so lookup code can fill parser declarations and namespace maps. Subclasses use protected helpers for module/runtime lookup, Objective-C lookup, namespace lookup, type copying, and source-origin recovery.

## Risks

The proxy is non-owning, so the real `ClangASTSource` must outlive Clang callbacks. `m_ast_context` and `m_clang_ast_context` are null until installation; callbacks before installation must be guarded. The ignored-name policy affects performance and visibility of `$`-prefixed names. Active lookup sets rely on stable uniqued C strings from `ConstString`. Importer ownership and scratch-AST cleanup are implicit contracts not visible from the header but critical to destructor behavior.

## Test/Build Signals

Build signals include compatibility with Clang `ExternalASTSource` virtual signatures and LLDB importer APIs. Runtime signals include successful proxy dispatch, namespace-map completion, type completion, ObjC lookup, and expression parsing where subclasses can override visible lookup without breaking base type lookup.
