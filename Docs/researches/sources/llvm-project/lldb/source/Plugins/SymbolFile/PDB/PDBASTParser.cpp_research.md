# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/PDB/PDBASTParser.cpp

## Purpose

This file implements `PDBASTParser`, which converts LLVM PDB `PDBSymbol` objects into LLDB/Clang types and declarations for the non-native PDB symbol-file path. It handles type creation, type completion, declaration lookup/creation, namespace reconstruction, record layout, base classes, members, methods, functions, variables, typedefs, arrays, pointers, enums, and builtins.

## Important APIs/data structures

- Translation helpers map PDB UDT kinds, built-in encodings, enum encodings, member access, MS inheritance models, and calling conventions to LLDB/Clang equivalents.
- `CreateLLDBTypeFromPDBType` is the main type factory for UDTs, enums, typedefs, functions/signatures, arrays, builtins, and pointers/member pointers.
- `CompleteTypeFromPDB` imports or completes forward C++ record declarations, delegating UDT completion to `CompleteTypeFromUDT`.
- `GetDeclForSymbol`, `GetDeclContextForSymbol`, and `GetDeclContextContainingSymbol` build or find Clang declarations and contexts for PDB symbols.
- `ParseDeclsForDeclContext` materializes declarations for a known context's children.
- `FindNamespaceDecl` searches cached namespace declarations, including anonymous namespaces.
- Record helpers `AddRecordMembers`, `AddRecordBases`, `AddRecordMethods`, and `AddRecordMethod` fill Clang records and `ClangASTImporter::LayoutInfo`.
- Caches in the class map UIDs to declarations, forward CXX records to PDB IDs, parent contexts to namespace declarations, and declaration contexts to PDB UIDs.

## Control flow

Type creation dispatches by `PDB_SymType`. UDTs create or reuse Clang record declarations, apply MS inheritance attributes, mark records as forward declarations when children exist, and wrap them in LLDB `Type` objects. Enums create Clang enum types and add constants. Typedefs resolve target types and create Clang typedef declarations. Function signatures resolve return/argument types and create Clang function types. Arrays resolve element types and create Clang arrays. Builtins and pointers map directly to Clang builtin/pointer/reference/member-pointer types.

Type completion removes a record from the forward-declaration map, fetches its PDB symbol by UID, disables external storage, and completes UDT contents. UDT completion resolves nested UDTs, adds bases, members, and methods, applies overrides/indirect fields, completes the tag, and stores layout info.

Declaration lookup first checks the UID cache. For class members, it completes the class and attempts to reuse cached class-child declarations, including matching template methods by RVA. Otherwise it creates variable or function declarations in a computed containing context. Context computation uses explicit class/function parents when available, then falls back to parsing fully qualified MSVC names into namespace/type/function contexts.

## Dependencies

- `SymbolFilePDB` supplies PDB session access and type UID resolution.
- LLDB Clang infrastructure supplies `TypeSystemClang`, `ClangASTImporter`, `ClangASTMetadata`, `ClangUtil`, `CompilerType`, and declaration creation APIs.
- LLVM PDB interfaces supply `PDBSymbol*` classes, enumerators, raw symbols, sessions, source files, and line numbers.
- `MSVCUndecoratedNameParser` is used to split qualified PDB names and drop scope components.
- LLDB `Declaration`, `Module`, `SymbolFile`, `TypeMap`, and logging APIs support metadata, diagnostics, and type wrapping.

## Integration points

- Owned by the Clang type system for `SymbolFilePDB`; it relies on `m_ast.GetSymbolFile()` and the backing `SymbolFilePDB` for PDB session/type access.
- Populates Clang declarations that LLDB later uses for expression parsing, member access, and type completion.
- Uses `ClangASTImporter` both for importable types and for explicit record layout data.
- Source information comes from PDB line/source-file APIs and is stored in LLDB `Declaration` objects.
- Namespace caches support `SymbolFilePDB` namespace lookup through `FindNamespaceDecl`.

## Risks

- Several PDB details are incomplete or lossy: scoped enums are not represented, method mangled names are TODO, and PDB cannot distinguish MSVC `double`/`long double` in some cases.
- Context reconstruction from decorated/undecorated names can create fake namespaces unless class/function parents are found first.
- Type completion can force incomplete member/base types to empty completed tags after reporting errors, which preserves progress but may hide real layout problems.
- Member-pointer handling asserts a class parent type exists.
- Record layout depends on PDB-reported offsets and lengths; incorrect producer data can cause bad Clang layouts.
- `GetDeclForSymbol` must reconcile duplicate symbols for static class variables and functions, so cache misses can create declarations that differ from original class-child declarations.

## Test/build signals

- Build signals include successful compilation against Clang AST APIs and LLVM PDB symbol classes.
- Type tests should cover UDTs, forward declarations, const/volatile variants, enums, typedefs, function signatures, arrays, pointers, references, member pointers, and builtins.
- Declaration tests should cover namespace lookup, anonymous namespaces, class members, static data members, free functions, template-like methods matched by RVA, and function parameters.
- Layout tests should validate base offsets, field offsets, bitfields, static constexpr initializers, virtual methods, inherited records, and incomplete-type error handling.
