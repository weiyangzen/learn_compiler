# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/SymbolCache.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/SymbolCache.h`
Core native symbol interning/cache layer. Important state includes the stable `Cache` of `NativeRawSymbol`s, maps from type indices/field-list members/global offsets/symbol-table offsets/addresses to `SymIndexId`, compiland/source-file caches, and line-table caches; key creation helpers are `createSymbol`, `createSymbolForType`, `createSimpleType`, and `getOrCreateFieldListMember`. Dependencies span `NativeSession`, DBI data, CodeView record deserialization, interval maps, and `PDBSymbol`; integration-wise nearly every symbol query funnels through this object. Risk/study note: id stability, deferred initialization, and mixed mutable caches make invariants and thread-safety assumptions important.
