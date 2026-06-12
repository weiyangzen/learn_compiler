# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangASTSource.cpp

## Purpose

`ClangASTSource.cpp` implements LLDB's Clang external AST source for expression parsing. It lets Clang resolve names, complete types, import declarations, answer namespace lookups, provide Objective-C method/property/ivar declarations, and delegate record layout while parsing expressions against target debug information, Clang modules, and Objective-C runtime data.

## Important APIs and Data Structures

- `ClangASTSource::InstallASTContext` binds the source to a parser `ASTContext`, `TypeSystemClang`, file manager, and `ClangASTImporter` map completer.
- `FindExternalVisibleDeclsByName`, `FindExternalVisibleDecls`, `FindExternalLexicalDecls`, `CompleteType`, and `layoutRecordType` implement the `ExternalASTSource` contract used by Clang Sema.
- `FindCompleteType`, `GetCompleteObjCInterface`, `FindObjCMethodDecls*`, `FindObjCPropertyAndIvarDecls*`, `FindDeclInModules`, and `FindDeclInObjCRuntime` provide fallback lookup and completion paths beyond the immediate imported decl origin.
- `FillNamespaceMap`, `CompleteNamespaceMap`, `LookupInNamespace`, and `AddNamespace` maintain importer namespace maps keyed by module and `CompilerDeclContext`.
- `CopyDecl`, `GetDeclOrigin`, and `GuardedCopyType` are thin safety wrappers around `ClangASTImporter`.
- `m_active_lexical_decls` and `m_active_lookups` prevent recursive lexical completion and name-lookup loops.

## Control flow

The parser installs this object as Clang's external source, then Clang calls `StartTranslationUnit`, which marks the translation unit as having external visible and lexical storage. On name lookup, `FindExternalVisibleDeclsByName` filters unsupported declaration-name kinds, delays expensive target lookup until a `$` name enables lookup, blocks recursive active lookups, builds a `NameSearchContext`, calls `FindExternalVisibleDecls`, and publishes results back to Clang.

For visible lookup, the implementation dispatches by context: namespaces are resolved through importer namespace maps, Objective-C interfaces search properties/ivars, translation-unit lookup searches target modules and root namespaces, and Objective-C selectors use `FindObjCMethodDecls`. Type lookup searches namespace-local or root-level debug types, then modules, then the Objective-C runtime. Namespace hits are copied into the parser AST and registered so later qualified lookups can continue inside the right module namespace.

Type completion first asks the importer to complete the current tag or Objective-C interface from its origin. If that fails for tags, `FindCompleteType` scans namespace maps or target images for a complete alternative and completes from that origin. Objective-C completion can redirect an imported interface to a more complete runtime/debug-cache interface and recursively completes superclasses. Lexical completion imports matching decls from the origin context and restores external lexical storage if only some decl kinds were loaded.

## Dependencies

This file depends on Clang AST/Sema interfaces, `ClangASTImporter`, `NameSearchContext`, `ClangModulesDeclVendor`, `ClangUtil`, `TypeSystemClang`, LLDB `Target`, `ModuleList`, `SymbolFile`, `Function`, `CompilerDeclContext`, and Objective-C language runtime support.

## Integration points

`ClangExpressionParser` installs the source through `CreateProxy` and `InstallASTContext`. `ClangExpressionDeclMap` subclasses this type and extends root lookup with variables, registers, persistent values, and functions. `ClangASTImporter` uses the `MapCompleter` callbacks for namespace completion and record layouts. Clang Sema consumes all copied `Decl` objects and type completions as if they were native parser AST declarations.

## Risks

Lookup gating and recursion guards are correctness and performance critical; overly eager lookup can import large debug-info graphs, while missing guard updates can recurse through Clang completion. `GuardedCopyType` rejects bad canonical types, so importer regressions may surface as missing expression names. Namespace-map registration must preserve module context or qualified lookups can resolve the wrong declaration. Objective-C fallback ordering across debug info, modules, symbols, and runtime can change behavior when incomplete interfaces disagree. Lexical completion currently avoids adding copied decls to the callback result vector because the importer already mutates the decl context; changing this can duplicate declarations.

## Test/Build Signals

Build signals include successful LLDB Clang expression-parser compilation with Clang AST API compatibility. Runtime signals include expression lookup of debug-info types, qualified namespace names, imported module types, Objective-C selectors/properties/ivars, superclass completion, and record layout. Regression coverage should exercise incomplete type completion, namespace lookup across multiple modules, Objective-C runtime fallback, and repeated lookups that would expose recursion or stale external-storage flags.
