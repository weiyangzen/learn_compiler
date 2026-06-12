# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/CxxModuleHandler.cpp

## Purpose

`CxxModuleHandler.cpp` helps Clang AST import reuse declarations from an attached C++ module, especially supported `std` template specializations that may not yet exist in the target AST.

## Important APIs and Data Structures

- `CxxModuleHandler::CxxModuleHandler(...)` records the `ASTImporter`, target `Sema`, and supported `std` templates.
- `makeScopes(...)` and `emulateLookupInCtxt(...)` reconstruct Sema lookup scopes for a declaration context.
- `MissingDeclContext` reports failures reconstructing local contexts.
- `getEqualLocalDeclContext(...)` maps a foreign decl context to the local AST context.
- `templateArgsAreSupported(...)` limits instantiation to type and integral arguments.
- `createDecl(...)` creates declarations and registers them with the importer.
- `tryInstantiateStdTemplate(...)` implements supported-template specialization import.

## Control flow

Import first checks handler validity, then only handles `ClassTemplateSpecializationDecl`s in namespace `std` with supported names and argument kinds. It finds the equivalent local namespace context, looks up the local class template, imports template arguments, reuses an existing specialization if present, or creates/registers a new specialization and attaches it to the template.

## Dependencies

The file depends on Clang AST importer, AST/Sema lookup/scopes/templates, `TypeSystemClang` to obtain Sema from an AST context, LLVM error/logging, and LLDB expression logs.

## Integration points

This handler is used by Clang AST import paths when expression parsing has imported C++ modules. It reduces duplicate imported declarations and allows expression types involving common STL templates to bind to module declarations.

## Risks

Scope reconstruction manually allocates `Scope` objects and must delete all non-translation-unit scopes. Only namespace contexts are supported; other contexts return errors. Template support is intentionally limited, and changing argument handling must update both validation and import logic.

## Test/Build Signals

Signals include expressions involving `std::vector`, smart pointers, pairs, allocators, and iterators with imported `std` modules; logs for missing contexts; no duplicate conflicting specializations; and importer mappings registered for created/reused declarations.
