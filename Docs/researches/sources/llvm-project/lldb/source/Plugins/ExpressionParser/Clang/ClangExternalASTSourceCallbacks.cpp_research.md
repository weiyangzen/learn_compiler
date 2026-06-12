# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangExternalASTSourceCallbacks.cpp

## Purpose

`ClangExternalASTSourceCallbacks.cpp` implements the bridge from Clang external AST callbacks to LLDB's `TypeSystemClang`. It completes types, lays out records, exposes Objective-C visible methods, and maps Clang modules to AST source descriptor IDs.

## Important APIs and Data Structures

- `CompleteType(TagDecl *)` and `CompleteType(ObjCInterfaceDecl *)` forward completion to `TypeSystemClang`.
- `layoutRecordType(...)` delegates record layout to LLDB's Clang type system.
- `FindExternalLexicalDecls(...)` triggers completion for tag declaration contexts.
- `FindExternalVisibleDeclsByName(...)` adds Objective-C methods from `noload_decls()`.
- `RegisterModule`, `getSourceDescriptor`, `getModule`, and `GetIDForModule` maintain `m_modules` and `m_ids`.

## Control flow

When Clang asks for lexical declarations in a tag context, the implementation completes that type and lets Clang discover its members. Visible-name lookup special-cases Objective-C interfaces because externally sourced methods are not otherwise installed in lookup tables. Module registration appends a module pointer, assigns a one-based ID, and later converts IDs back to `ASTSourceDescriptor`s.

## Dependencies

This file depends on Clang `Decl`, Objective-C declarations, modules, AST source descriptors, and `TypeSystemClang` completion/layout services.

## Integration points

It is installed as an `ExternalASTSource` for Clang AST contexts that LLDB owns. `ClangModulesDeclVendor` and module-aware type importing can use the module ID mapping to describe external module sources back to Clang.

## Risks

`GetIDForModule` indexes `m_ids[module]`, which can create a zero entry for an unregistered module; callers must treat zero as absent. Lexical lookup currently ignores the requested declaration kind beyond forcing completion. Objective-C method lookup must stay aligned with Clang's external-source lookup behavior.

## Test/Build Signals

Signals include record layout matching debug-info types, completed C/C++/Objective-C declarations being visible in expressions, Objective-C method completion during lookup, and module IDs round-tripping through `getSourceDescriptor`.
