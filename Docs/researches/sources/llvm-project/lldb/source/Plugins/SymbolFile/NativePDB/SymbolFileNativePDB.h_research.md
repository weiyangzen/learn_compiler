# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/NativePDB/SymbolFileNativePDB.h

## Purpose

This header declares the `lldb_private::npdb::SymbolFileNativePDB` class, the LLDB `SymbolFileCommon` implementation for native PDB debug information. It defines the plugin surface LLDB calls, the private PDB-to-LLDB construction helpers, and the caches used to lazily materialize PDB symbols.

## Important APIs/data structures

- Public plugin API: `Initialize`, `Terminate`, `DebuggerInitialize`, `GetPluginNameStatic`, `GetPluginDescriptionStatic`, `CreateInstance`, `CalculateAbilities`, `InitializeObject`, and `GetDebugInfoSize`.
- LLDB symbol APIs overridden by this class include compile-unit parsing, function parsing, line-table parsing, type parsing, variable parsing, symbol lookup, namespace lookup, declaration lookup, type completion, and symbol-table population.
- Private creation/caching APIs include `Create*` and `GetOrCreate*` methods for compile units, functions, blocks, types, typedefs, globals, locals, and constants.
- `LineTableEntryComparator` orders line-table entries by file address for set-based merge behavior.
- `RangeSourceLineVector` and `InlineSite` store inline-function ranges and line entries decoded from `S_INLINESITE` records.
- Caches include `m_global_vars`, `m_local_variables`, `m_blocks`, `m_functions`, `m_compilands`, `m_types`, `m_inline_sites`, `m_parent_types`, UDT source declarations, and `UniqueCStringMap` indexes for type/function/global names.
- `UdtDeclaration` represents source-file and line metadata for UDTs, with the source filename index coming either from IPI `LF_STRING_ID` or the PDB string table.

## Control flow

LLDB enters through the overridden `SymbolFile` interface. Public methods generally acquire or return high-level LLDB objects, while private helpers deserialize CodeView/PDB records and populate caches. Lazy `GetOrCreate*` methods are the central pattern: a UID is checked in a dense map, constructed on miss, and later reused by line, variable, block, type, and declaration queries.

Type and declaration flows depend on the C++ type system. `GetTypeSystemForLanguage` obtains an LLDB type system and sets this symbol file on it. Type APIs then ask the native PDB AST builder for `CompilerType` objects before wrapping them in LLDB `Type` instances.

## Dependencies

- Base class and LLDB symbols: `SymbolFileCommon`, `LineTable`, `CompileUnit`, `Function`, `Block`, `Type`, `Variable`, `CompilerDecl`, and `CompilerDeclContext`.
- Native PDB support classes: `PdbIndex`, `CompileUnitIndex`, `PdbAstBuilder`, and `PdbSymUid`.
- LLVM containers and PDB/CodeView records: `DenseMap`, `CVRecord`, `SymbolRecord`, `PDBTypes`, and CodeView type records.
- `UdtRecordCompleter` is a friend so it can access native PDB internals such as anonymous IDs and parent-type lookup.

## Integration points

- The class is the native backend selected by `SymbolFilePDB::UseNativePDB()` in the implementation.
- It exposes `GetPDBFile()` and `GetIndex()` for collaborators that need direct native PDB access.
- It collaborates with Clang through `PdbAstBuilder` and type-system hooks to complete record types and resolve declarations.
- It stores lookup indexes used by LLDB's `FindFunctions`, `FindGlobalVariables`, and `FindTypes` APIs.

## Risks

- The header exposes a broad, stateful lazy cache surface; ordering assumptions between parse calls, type-system initialization, and cache population are important.
- `anonymous_id` is a decrementing UID source near `LLDB_INVALID_UID`, so collisions would be serious if other UID namespaces overlap.
- Friend access for `UdtRecordCompleter` couples UDT layout completion to symbol-file internals.
- Several public overrides are declared even when the implementation is empty or best-effort, such as regex function search and `GetTypes`.

## Test/build signals

- Compile-time signals include successful inclusion with LLVM CodeView/PDB headers and LLDB symbol/type headers.
- ABI/API signals are LLDB plugin builds that instantiate `SymbolFileNativePDB` and satisfy all virtual methods from `SymbolFileCommon`.
- Behavioral tests should target the lazy cache methods indirectly through LLDB commands for functions, variables, types, namespaces, inline blocks, and type completion.
