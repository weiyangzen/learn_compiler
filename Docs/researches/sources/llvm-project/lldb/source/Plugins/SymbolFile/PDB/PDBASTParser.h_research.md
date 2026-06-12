# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/PDB/PDBASTParser.h

## Purpose

This header declares `PDBASTParser`, the parser that maps LLVM PDB symbols into Clang AST and LLDB type/declaration objects for `SymbolFilePDB`. It exposes the type-creation, type-completion, declaration, declaration-context, and namespace APIs used by the PDB plugin.

## Important APIs/data structures

- Public API: `CreateLLDBTypeFromPDBType`, `CompleteTypeFromPDB`, `GetDeclForSymbol`, `GetDeclContextForSymbol`, `GetDeclContextContainingSymbol`, `ParseDeclsForDeclContext`, `FindNamespaceDecl`, and `GetClangASTImporter`.
- Private record-building helpers: `AddEnumValue`, `CompleteTypeFromUDT`, `AddRecordMembers`, `AddRecordBases`, `AddRecordMethods`, and `AddRecordMethod`.
- Cache typedefs include `CXXRecordDeclToUidMap`, `UidToDeclMap`, `NamespacesSet`, `ParentToNamespacesMap`, and `DeclContextToUidMap`.
- PDB enumerator typedefs provide strongly typed iteration over data members, base classes, and functions.
- Member fields store the owning `TypeSystemClang`, a `ClangASTImporter`, forward-record UID map, UID-to-declaration map, namespace caches, and declaration-context UID map.

## Control flow

Clients ask the parser to create LLDB types from PDB type symbols or complete an existing Clang compiler type. During these operations the parser resolves child PDB symbols, creates or looks up Clang declarations, records declaration/context caches, and installs layout data. Declaration-context APIs resolve symbol containment either from PDB parent IDs or from parsed qualified names, then cache namespace and context associations for later lookup.

## Dependencies

- Forward-declared LLVM PDB classes keep the header light while binding it to PDB symbol concepts.
- Forward-declared Clang declaration classes and LLDB `TypeSystemClang`/`CompilerType` represent the AST surface this parser modifies.
- `ClangASTImporter` is included because the parser owns an importer and exposes it by reference.
- `SymbolFilePDB` is forward-declared for implementation-side access to PDB sessions and symbol-file methods.

## Integration points

- Constructed with a `TypeSystemClang` reference, making it part of the Clang type system's PDB support.
- Used by `SymbolFilePDB` to satisfy LLDB type, declaration, and namespace requests.
- Maintains caches that are essential for avoiding duplicate Clang declarations and for completing forward declarations without recursion.

## Risks

- The parser owns mutable AST and cache state, so callers need consistent symbol-file/type-system lifetime.
- Forward declaration and UID caches must stay synchronized with `SymbolFilePDB::ResolveTypeUID` results.
- Namespace search depends on the parser having already seen or parsed relevant declaration contexts.
- The header exposes no explicit cache invalidation mechanism.

## Test/build signals

- Compile-time signals include successful use of the public parser API by `SymbolFilePDB` and compatibility with Clang/LLVM PDB forward declarations.
- Runtime signals include repeated type/declaration lookup returning stable declarations instead of duplicates.
- Namespace and context lookup tests should call both eager declaration parsing and direct symbol lookup paths.
