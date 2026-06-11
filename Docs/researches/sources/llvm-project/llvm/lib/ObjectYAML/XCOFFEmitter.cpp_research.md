# Research: sources/llvm-project/llvm/lib/ObjectYAML/XCOFFEmitter.cpp

Source group: `group-006372-c4fa48a38531`
Grouped report: `Docs/researches/groups/group-006372-c4fa48a38531_research.md`

## `sources/llvm-project/llvm/lib/ObjectYAML/XCOFFEmitter.cpp`
- Purpose: XCOFF emitter with substantial pre-write normalization; computes derived headers, section indices/offsets, relocations, symbol table layout, auxiliary headers, and string table contents before serializing.
- Important symbols/configuration: `XCOFFWriter` stages work through `assignAddressesAndIndices`, `initSectionHeaders`, `initRelocations`, `initFileHeader`, `initAuxFileHeader`, and `initStringTable`; writing paths cover file/aux headers, section data, relocations, symbols, and many auxiliary symbol entry variants (`CsectAuxEnt`, `FileAuxEnt`, `FunctionAuxEnt`, `ExcpetionAuxEnt`, section aux entries).
- Dependencies/integration/risk notes: depends on XCOFF constants/object definitions, big-endian writer, and `StringTableBuilder`; highest-risk areas are offset-overwrite detection, 32/64-bit format divergence, string-table substitution rules, section-name-to-index mapping, and deliberate support for inconsistent counts/offsets useful in test generation.
