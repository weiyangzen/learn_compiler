# Research: sources/llvm-project/llvm/lib/ObjectYAML/ELFYAML.cpp

Source group: `group-006372-c4fa48a38531`
Grouped report: `Docs/researches/groups/group-006372-c4fa48a38531_research.md`

## `sources/llvm-project/llvm/lib/ObjectYAML/ELFYAML.cpp`
- Purpose: core ELF YAML schema implementation for `obj2yaml`/`yaml2obj`; defines scalar enum/bitset traits for ELF constants, object accessors like `Object::getOSAbi/getMachine`, and most `MappingTraits` for headers, symbols, relocations, and section variants.
- Important symbols/configuration: machine/ABI-sensitive decoding is pervasive (`ELF_EF`, `ELF_SHT`, `ELF_SHF`, `ELF_REL`, `ELF_DYNTAG`); `NormalizedOther` normalizes symbol `st_other`; `NormalizedMips64RelType` splits packed MIPS64 relocation fields; `MappingTraits<std::unique_ptr<ELFYAML::Chunk>>` is the factory/dispatcher for section subclasses and pseudo-chunks like `Fill` and `SectionHeaderTable`.
- Dependencies/integration/risk notes: heavily depends on `llvm/BinaryFormat/ELF*`, `DynamicTags.def`, relocation `.def` tables, ARM EHABI, MIPS ABI flags, and `IO` context carrying the current `ELFYAML::Object`; main risk is behavior hidden behind machine/class/OSABI context and output-vs-input asymmetry, plus many validation rules only fire in mapping/validate paths.
