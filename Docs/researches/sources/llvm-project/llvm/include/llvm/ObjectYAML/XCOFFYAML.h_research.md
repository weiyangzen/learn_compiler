# Research: sources/llvm-project/llvm/include/llvm/ObjectYAML/XCOFFYAML.h

Source group: `group-006226-e05f9e594f56`
Grouped report: `Docs/researches/groups/group-006226-e05f9e594f56_research.md`

## `sources/llvm-project/llvm/include/llvm/ObjectYAML/XCOFFYAML.h`
Purpose: defines YAML-side models for XCOFF objects, including headers, sections, relocations, symbols, auxiliary symbol entries, and string table content. Important symbols: `FileHeader`, `AuxiliaryHeader`, `Section`, `Relocation`, `Symbol`, `StringTable`, polymorphic `AuxSymbolEnt` hierarchy (`FileAuxEnt`, `CsectAuxEnt`, `FunctionAuxEnt`, `ExcpetionAuxEnt`, `BlockAuxEnt`, DWARF/stat section aux entries), and top-level `Object`. Dependencies: `llvm/BinaryFormat/XCOFF.h`, generic YAML helpers, `optional`, vectors, and enum/bitset trait specializations. Integration role: captures XCOFF’s unusually rich symbol auxiliary-entry encoding in a YAML-friendly, runtime-dispatched form. Risks/study notes: many fields are conditional on XCOFF32 vs XCOFF64; the typo-named `ExcpetionAuxEnt` is part of the ABI of this header and may propagate into implementations/tests.
