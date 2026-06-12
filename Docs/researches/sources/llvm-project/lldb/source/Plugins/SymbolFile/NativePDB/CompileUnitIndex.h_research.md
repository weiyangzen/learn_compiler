# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/NativePDB/CompileUnitIndex.h

## Purpose
`CompileUnitIndex.h` declares data structures for caching per-compiland information from a PDB. It gives NativePDB callers a single access point for module debug streams, source files, symbols, inline data, and line tables.

## Important APIs/data structures
`CompilandIndexItem` contains a `PdbCompilandId`, `ModuleDebugStreamRef`, `DbiModuleDescriptor`, `StringsAndChecksumsRef`, file list, address-to-symbol map, optional `Compile3Sym`, optional `ObjNameSym`, LF_BUILDINFO type indices, inlinee line map, and a `GlobalLineTable` range map.

`CompileUnitIndex` owns a `DenseMap<uint16_t, unique_ptr<CompilandIndexItem>>` and exposes `GetOrCreateCompiland`, const/non-const `GetCompiland`, and `GetMainSourceFile`.

## Control flow
Callers ask for a compiland by module index. Existing items are returned immediately; otherwise implementation loads and indexes the module stream. Read-only `GetCompiland` returns null for uncached modules.

## Dependencies
The header depends on LLDB `RangeMap`, LLVM `DenseMap`, CodeView inlinee-line/string/symbol/type structures, PDB module debug streams and descriptors, and `PdbSymUid`.

## Integration points
It is owned by `PdbIndex` and consumed by NativePDB symbol resolution, AST building, variable-location parsing, inline-function support, and line-table construction.

## Risks
`ModuleDebugStreamRef` and `StringRef` members reference data backed by the mapped PDB, so lifetime must not outlive `PdbIndex`/`PDBFile`. `m_symbols_by_va` is intentionally ordered for range searches and should not be replaced with an unordered map without changing lookup logic.

## Test/build signals
Validation should confirm compiland cache behavior, source-file list construction, address-to-symbol map use, inline map population, and line-table range data for PDB-backed compile units.
