# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/SymbolCache.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/SymbolCache.cpp`
- Central symbol/source-file cache and lookup engine: creates concrete native symbols from type records, global symbol offsets, publics, functions by address, inline sites, compilands, and source files; also builds line tables.
- Important subsystems are simple-type creation, forward-ref/full-decl resolution via TPI, address interval caches (`AddressToSymbolId`, module-derived ranges), public-symbol binary search, and `findLineNumbersByVA()` over decoded C13 line subsections plus checksum tables.
- Integration is the main bridge from raw streams to `PDBSymbol` objects. Risks: many unsupported symbol/type kinds become placeholders, function lookup depends on section-contribution ranges being non-overlapping, and line/source APIs assume checksum/string data are present and coherent.
