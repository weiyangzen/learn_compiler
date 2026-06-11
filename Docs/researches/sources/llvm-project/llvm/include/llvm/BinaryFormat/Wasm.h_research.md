# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/Wasm.h

Source group: `group-006167-d295c5456bf4`
Grouped report: `Docs/researches/groups/group-006167-d295c5456bf4_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/Wasm.h`
- Purpose: master header for WebAssembly object/binary constants and lightweight data model structs used by LLVM wasm readers/writers/linkers.
- Key symbols: section/type/opcode/relocation-related constants; structs for dylink metadata, producers, features, exports, limits, tables, globals, imports, functions, data/elem segments, relocations, symbol info, signatures, linking data; helpers `toString`, `relocTypetoString`, `sectionTypeToString`, `relocTypeHasAddend`.
- Integration/risk/study: depends on `WasmRelocs.def`; many structs intentionally model only a subset of evolving wasm GC/reference-type features (`OTHERREF`, limited elem/init expr modeling), so callers must preserve raw bodies where structured coverage is incomplete.
