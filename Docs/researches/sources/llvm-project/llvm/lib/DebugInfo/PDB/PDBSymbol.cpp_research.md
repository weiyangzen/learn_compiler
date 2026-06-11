# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/PDBSymbol.cpp

Source group: `group-006329-ce646631d2e1`
Grouped report: `Docs/researches/groups/group-006329-ce646631d2e1_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/PDBSymbol.cpp`
Purpose: implements the user-facing base symbol wrapper, symbol factory, child enumeration helpers, and recursive ID-field dumping. Key pieces are `createSymbol`/`create`, the `RawSymbol` vs `OwnedRawSymbol` ownership split, `defaultDump`, `getChildStats`, and `dumpSymbolIdField`. Integration: this is the main adapter from `IPDBRawSymbol`/`IPDBSession` to typed `PDBSymbol*` objects used throughout PDB consumers. Risks/study: factory coverage must track `PDB_SymType`; borrowed `IPDBRawSymbol &` lifetimes are external; `dumpSymbolIdField` intentionally recurses only one level.
