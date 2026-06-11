# Research: sources/llvm-project/llvm/lib/ObjectYAML/XCOFFYAML.cpp

Source group: `group-006373-f4d78ad2b294`
Grouped report: `Docs/researches/groups/group-006373-f4d78ad2b294_research.md`

## `sources/llvm-project/llvm/lib/ObjectYAML/XCOFFYAML.cpp`
- Purpose: implements YAML traits for XCOFF object serialization/deserialization, mapping YAML keys onto `XCOFFYAML::*` model structs and enum/bitset types.
- Important symbols: `Object::Object()` zero-initializes `Header`; `ScalarBitSetTraits`/`ScalarEnumerationTraits` expose textual YAML names for XCOFF flags and enums; `MappingTraits<...>::mapping` defines the YAML schema for headers, sections, relocations, symbols, string tables, and the top-level `!XCOFF` tag.
- Key integration point: `MappingTraits<std::unique_ptr<AuxSymbolEnt>>::mapping` uses `IO.getContext()` to inspect `Object.Header.Magic` and select 32-bit vs 64-bit auxiliary symbol layouts, enforcing format-specific validity with `IO.setError`.
- Dependencies: `llvm/ObjectYAML/XCOFFYAML.h`, `llvm/BinaryFormat/XCOFF.h`, LLVM YAML I/O APIs, and RTTI-style `cast<>` on derived aux entry classes.
- Risks: format discrimination depends on the header magic being set before aux entries are parsed; `AUX_EXCEPT`/`AUX_STAT` are hard-rejected for the wrong bitness; there is a visible typo in `ExcpetionAuxEnt`, so name consistency matters across declarations/usages.
- Study notes: this file is schema glue, not binary emission logic. To understand field meanings, pair it with the XCOFF YAML model declarations and the actual `yaml2xcoff` writer.
