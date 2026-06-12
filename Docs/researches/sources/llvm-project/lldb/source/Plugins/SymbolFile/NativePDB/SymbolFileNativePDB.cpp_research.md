# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/NativePDB/SymbolFileNativePDB.cpp

## Purpose

This file implements LLDB's cross-platform native PDB `SymbolFile` plugin. It loads and validates a matching PDB for PE/COFF objects, builds a `PdbIndex`, exposes compile units, line tables, functions, blocks, variables, types, namespaces, and declaration contexts to LLDB, and bridges CodeView/PDB records into Clang-backed LLDB type objects.

## Important APIs/data structures

- `SymbolFileNativePDB::{Initialize,Terminate,CreateInstance,CalculateAbilities,InitializeObject}` register the plugin, decide whether a PDB can be used, construct `PdbIndex`, set image load addresses, parse section contributions, and attach the symbol file to the C++ type system.
- `findMatchingPDBFilePath` and `loadMatchingPDBFile` locate a PDB from the executable debug directory, executable directory, or LLDB debug-file search paths, then verify the PDB GUID.
- Type construction APIs include `CreateModifierType`, `CreatePointerType`, `CreateSimpleType`, `CreateTagType`, `CreateArrayType`, `CreateFunctionType`, `CreateProcedureType`, `CreateTypedef`, `CreateAndCacheType`, and `GetOrCreateType`.
- Symbol creation APIs include `CreateCompileUnit`, `CreateFunction`, `CreateBlock`, `CreateGlobalVariable`, `CreateConstantSymbol`, `CreateLocalVariable`, and their `GetOrCreate*` cache wrappers.
- Lookup APIs include `ResolveSymbolContext`, `FindGlobalVariables`, `FindFunctions`, `FindTypes`, `FindNamespace`, `FindSymbolScope`, `FindMangledFunctionName`, and `FindMangledSymbol`.
- `InlineSite` stores reconstructed inline-call block state: parent scope ID, `InlineFunctionInfo`, address ranges, and line-table entries.
- Internal caches map opaque LLDB UIDs to variables, blocks, functions, compile units, types, inline sites, UDT declarations, and base-name indexes for function/type/global lookup.

## Control flow

Plugin startup registers `native-pdb`; `CalculateAbilities` lazily opens either an `ObjectFilePDB` or a matched external PDB and constructs `PdbIndex`. `InitializeObject` records object load address, parses section contributions, attaches the symbol file to the Clang type system, and builds type parent/name maps.

Compile-unit parsing indexes DBI modules, skipping the final linker dummy module. Functions are discovered by scanning compiland symbol arrays for `S_LPROC32`/`S_GPROC32`, then deserializing procedure records, resolving their CodeView function type, finding a mangled public symbol by address, and creating LLDB `Function` objects.

Type creation is demand-driven. Simple, modifier, pointer, tag, enum, union, array, procedure, member-function, and typedef records are deserialized from TPI/IPI streams and converted through `PdbAstBuilder`. Forward UDTs are redirected to full declarations when possible, and the resulting `TypeSP` is inserted into LLDB's `TypeList`.

Line-table parsing first ingests `DEBUG_S_LINES` subsections into a sorted set and a temporary compiland global line-range table. It then scans each function's `S_INLINESITE` records, decodes binary annotations into inline ranges and line entries, merges the more precise inline entries into the line set, and finally installs a `LineTable` on the compile unit.

Variable parsing splits global and local paths. Globals come from the globals stream and become absolute/TLS/static variables or constants with DWARF-expression-backed locations. Locals are parsed recursively by block/function scope, using CodeView local records plus `DWARFLocationExpression` helpers, and parameters are inferred from the function signature's parameter count.

## Dependencies

- LLDB core symbol infrastructure: `Module`, `ObjectFile`, `CompileUnit`, `Function`, `Block`, `LineTable`, `Variable`, `VariableList`, `SymbolContext`, `TypeList`, `PluginManager`.
- LLDB Clang integration: `TypeSystemClang`, `ClangUtil`, `MSVCUndecoratedNameParser`, `PdbAstBuilder`, `PdbAstBuilderClang`.
- Native PDB local helpers: `PdbIndex`, `CompileUnitIndex`, `PdbSymUid`, `PdbUtil`, `DWARFLocationExpression`, `UdtRecordCompleter`.
- LLVM CodeView/PDB APIs: DBI, TPI, IPI, publics, globals, symbol streams, type visitors/deserializers, line subsections, COFF object debug-directory helpers.

## Integration points

- Registered as the `"native-pdb"` `SymbolFile` plugin but gated by `SymbolFilePDB::UseNativePDB()`.
- Uses `ObjectFilePDB` directly for `.pdb` objects and `ObjectFile`/COFF debug directory data for executable-to-PDB matching.
- Exposes Clang declarations and contexts through `PdbAstBuilder` so expression parsing and type completion can ask LLDB for PDB-backed entities.
- Feeds LLDB's symbol table from the publics stream through `AddSymbols`.
- Shares native helpers with the DIA-style PDB plugin through common CodeView register/location utilities and by linking the native PDB plugin from the PDB plugin.

## Risks

- `IsFunctionPrologue` and `IsFunctionEpilogue` are unimplemented, so line-table prologue/epilogue markings are incomplete.
- The PDB matching path verifies only GUID and not age, which may be insufficient for stale PDB detection depending on upstream expectations.
- Inline-site reconstruction depends on subtle binary-annotation state transitions and line-range lookup; nested inline sites and terminal line entries are high-risk for off-by-one or precedence errors.
- Type creation bails out on unsupported simple pointer modes and unrecognized CodeView records, which can silently remove types from LLDB views.
- UDT declaration resolution is best-effort and logs errors when no source-line record exists.
- Local variable parsing relies on parameter-count heuristics and skips some constants at compile-unit scope to avoid known crashes with record-typed constants.
- The full type scan is one-shot and shared across compile units, so cache invalidation or partial failures can affect later lookups.

## Test/build signals

- Build coverage comes through the native PDB and PDB symbol-file plugins and their dependencies on LLVM DebugInfoPDB/CodeView and LLDB Clang type-system libraries.
- Good functional signals include LLDB tests that load PE/COFF binaries with PDBs and validate compile units, source line breakpoints, inline frames, function lookup by mangled/base/method name, global/local variables, constants, typedefs, nested UDTs, and namespace lookup.
- Regression tests should exercise stripped PDBs because `CalculateAbilities` removes block/local-variable support when DBI reports stripped data.
- Layout/type tests should include forward declarations, nested classes, anonymous namespaces, x86 `__cdecl` mangled-name stripping, arrays, member pointers, TLS variables, and optimized-away locals.
