# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/NativePDB/PdbAstBuilderClang.cpp

## Purpose
`PdbAstBuilderClang.cpp` implements the Clang-backed AST builder for NativePDB. It translates CodeView/PDB type and symbol records into Clang declarations, declaration contexts, function signatures, variables, namespaces, records, enums, arrays, pointers, and typedefs.

## Important APIs/data structures
The implementation centers on `PdbAstBuilderClang`. It maintains UID-to-decl and UID-to-type maps, decl completion status, known/parsed namespace sets, parent-to-namespace mapping, and a C++ record method map to avoid duplicate method declarations.

Key flows include `GetOrCreateDeclForUid`, `GetOrCreateClangDeclContextForUid`, `GetParentClangDeclContext`, `GetOrCreateClangType`, `CreateType`, `CreateRecordType`, `CreateEnumType`, `CreateFunctionType`, `GetOrCreateFunctionDecl`, `CreateFunctionParameters`, `CompleteTagDecl`, and `ParseDeclsForContext`.

## Control flow
Type creation is lazy. Simple CodeView types map to LLDB basic types; modifiers, pointers, arrays, procedures, member functions, records, and enums deserialize their CodeView records and create Clang types. Forward UDTs are resolved to full declarations when possible, while records/enums are initially created with external storage and completed later by `CompleteTagDecl` through `UdtRecordCompleter`.

Declaration-context reconstruction uses explicit PDB parent maps when available, symbol scopes for local symbols, and MSVC undecorated/demangled names to create namespace or record contexts. Function declarations parse procedure records, derive storage class, strip parent scope prefixes, and create parameters from early local/register records in the function scope. Namespace and translation-unit parsing are expensive and guarded by `once_flag` where possible.

## Dependencies
The file depends on LLVM CodeView symbol/type visitors and deserializers, PDB DBI/publics/symbol/TPI streams, Microsoft demangling, `PdbUtil`, `SymbolFileNativePDB`, `UdtRecordCompleter`, LLDB Clang type-system utilities, `ClangASTImporter`, `MSVCUndecoratedNameParser`, modules/object files, logging, and assertions.

## Integration points
It implements `PdbAstBuilder`, is owned by `SymbolFileNativePDB`, consumes `PdbIndex`, and feeds LLDB's `TypeSystemClang`. It also participates in external type completion, namespace lookup, function/block/variable declaration creation, and AST dumping.

## Risks
The file relies on heuristic reconstruction for namespaces and scopes because PDB does not explicitly represent all source contexts. Bad decorated names, missing parent type maps, or template scopes without parent debug info can force fallback behavior. Lazy completion requires careful status tracking to avoid recursion or incomplete types. Duplicate method avoidance uses name/type pairs and may miss edge cases with overload metadata.

## Test/build signals
High-value tests include C++ records/enums with forward declarations, nested classes/namespaces, methods and overloads, inline functions, local blocks and variables, typedefs, arrays/pointers/member pointers, calling conventions, variadic functions, translation-unit/namespace parsing, and type completion through LLDB expression/type commands.
