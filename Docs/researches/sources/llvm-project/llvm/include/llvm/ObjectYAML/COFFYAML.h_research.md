# Research: sources/llvm-project/llvm/include/llvm/ObjectYAML/COFFYAML.h

Source group: `group-006225-a593dc9a1d0b`
Grouped report: `Docs/researches/groups/group-006225-a593dc9a1d0b_research.md`

## `sources/llvm-project/llvm/include/llvm/ObjectYAML/COFFYAML.h`
- Purpose: YAML schema for COFF/PE objects, including sections, symbols, relocations, optional headers, CodeView debug payloads, and structured section data.
- Important symbols: `COFFYAML::Object`, `PEHeader`, `Section`, `Symbol`, `Relocation`, `SectionDataEntry`; many `ScalarEnumerationTraits` / `MappingTraits`; helper bitwise operators for COFF enums.
- Dependencies/integration: ties together COFF binary structs, LLVM object COFF helpers, and CodeView YAML types; used by YAML conversion tools to construct or inspect COFF binaries with rich debug data.
- Risks/study notes: schema intentionally diverges from exact COFF layout to improve authoring, so mapping code is where binary correctness is enforced. Note relocation target disambiguation via optional direct symbol-table indices.
