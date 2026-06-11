# Research: sources/llvm-project/llvm/lib/ObjectYAML/CodeViewYAMLTypes.cpp

Source group: `group-006370-882be1c56dbb`
Grouped report: `Docs/researches/groups/group-006370-882be1c56dbb_research.md`

## `sources/llvm-project/llvm/lib/ObjectYAML/CodeViewYAMLTypes.cpp`
- Purpose: bidirectional YAML mapping for CodeView type and member records used in `.debug$T`/`.debug$P`.
- Important symbols/config: `LeafRecordBase`/`LeafRecordImpl<T>` and `MemberRecordBase`/`MemberRecordImpl<T>` drive per-kind conversion; `LeafRecordImpl<FieldListRecord>` special-cases member streams via `ContinuationRecordBuilder`; `fromDebugT` and `toDebugT` are the top-level binary/YAML bridges.
- Dependencies/integration: depends on CodeView type builders, deserializers, visitors, continuation records, YAML traits, and COFF debug-section magic; complements `CodeViewYAMLSymbols.cpp` and is used by COFF emission.
- Risks/study notes: ABI fidelity is sensitive to record alignment, continuation handling, and `.def`-based dispatch coverage; unknown leafs round-trip raw bytes; many parsers use `cantFail`/`assert`, so malformed debug type data is not handled defensively in this file.
