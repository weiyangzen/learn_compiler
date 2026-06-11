# Research: sources/llvm-project/llvm/lib/ObjectYAML/COFFYAML.cpp

Source group: `group-006370-882be1c56dbb`
Grouped report: `Docs/researches/groups/group-006370-882be1c56dbb_research.md`

## `sources/llvm-project/llvm/lib/ObjectYAML/COFFYAML.cpp`
- Purpose: YAML schema layer for COFF objects, PE headers, sections, symbols, relocations, and load-config structures.
- Important symbols/config: extensive enum/bitset traits normalize COFF numeric fields into named YAML values; mapping logic is machine-aware for relocation type decoding and register/PE interpretation; `mapLoadConfig` conditionally exposes load-config fields based on serialized `Size`.
- Dependencies/integration: depends on `COFFYAML.h`, `YAMLTraits`, and COFF binary-format enums; consumed by `COFFEmitter.cpp`.
- Risks/study notes: IO context is central because relocation/register decoding keys off `COFF::header`; section mapping rejects `StructuredData` combined with raw `SectionData` or explicit `SizeOfRawData`; load-config mapping intentionally mirrors variable-sized ABI layouts, so size mistakes can silently hide fields.
