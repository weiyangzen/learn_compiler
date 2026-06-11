# Research: sources/llvm-project/llvm/lib/DebugInfo/BTF/BTFParser.cpp

Source group: `group-006320-f05a437e33eb`
Grouped report: `Docs/researches/groups/group-006320-f05a437e33eb_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/BTF/BTFParser.cpp`
Implements parsing and symbolization for `.BTF` and `.BTF.ext` sections, including type-table loading, line info, field relocation records, and human-readable CO-RE relocation descriptions. Key routines are `parse`, `parseBTF`, `parseTypesInfo`, `parseBTFExt`, `parseLineInfo`, `parseRelocInfo`, `findLineInfo`, `findFieldReloc`, `findType`, and `symbolize`; notable helpers include the `Err` builder, `byteSize`, modifier-skipping/printing, and relocation-kind grouping. Dependencies include `ObjectFile`, `SectionRef`, `DataExtractor`, endian swapping, BTF type/record layouts, and LLVM string/format helpers. Integration role: this is the full BTF reader used by `BTFContext` and likely other tooling; risks are raw-buffer reinterpretation, strict size validation, dependence on section names existing in the ELF, and fallback/error text paths for malformed relocation specs. Study notes: `symbolize` is a separate concern from parsing and is worth reading independently once the binary layout is understood.
