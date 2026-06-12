# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/CxxModuleHandler.h

## Purpose

`CxxModuleHandler.h` declares a helper for importing declarations into an AST context that has C++ modules attached, with special support for safe `std` template specialization handling.

## Important APIs and Data Structures

- `CxxModuleHandler` stores an `ASTImporter`, target `Sema`, and supported template-name set.
- `Import(clang::Decl *)` attempts module-aware import and returns an optional declaration.
- `isValid()` reports whether a target Sema was available.
- `tryInstantiateStdTemplate(...)` is the private specialization path.

## Control flow

An AST importer constructs the handler with importer and target AST context. Import calls either return a module-backed/local specialization or no result so normal AST importer behavior can continue.

## Dependencies

The header depends on Clang `ASTImporter`, `Sema`, LLVM `StringSet`, and `std::optional`.

## Integration points

This class fits into Clang AST import support for expressions using imported C++ modules, especially standard-library declarations.

## Risks

The handler is inert without a valid Sema. Supported templates are intentionally enumerated rather than general, so unsupported STL or user templates fall back to normal import.

## Test/Build Signals

Signals include `isValid()` only when target AST/Sema exists, optional import results for supported `std` templates, and normal importer fallback for unsupported declarations.
