# Research: sources/llvm-project/llvm/include/llvm/TextAPI/DylibReader.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/TextAPI/DylibReader.h`
Purpose: public entry points for extracting TextAPI-style records/interface data from Mach-O dylibs. Important symbols: `ParseOption`, `readFile`, `get`, `SymbolToSourceLocMap`, `accumulateSourceLocFromDSYM`. Dependencies: `MemoryBufferRef`, `ArchitectureSet`, `RecordsSlice`, `StringMap`, `InterfaceFile`, `Target`. Integration role: binary-input side of TextAPI, producing either low-level `Records` or higher-level `InterfaceFile`. Risks/study notes: `ParseOption` allows selective extraction (`MachOHeader`, `SymbolTable`, `Undefineds`), implying performance/precision tradeoffs; DSYM source-location collection is auxiliary and separate from main parsing.
