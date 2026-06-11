# Research: sources/llvm-project/llvm/lib/CodeGen/MIRYamlMapping.cpp

Source group: `group-006288-fe4c3932567e`
Grouped report: `Docs/researches/groups/group-006288-fe4c3932567e_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MIRYamlMapping.cpp`
- Purpose: implements YAML-facing frame-index translation for MIR serialization/deserialization. `FrameIndex::FrameIndex` encodes whether an index is fixed and normalizes fixed-object indices relative to `MachineFrameInfo::getObjectIndexBegin()`.
- Important symbols: `FrameIndex::getFI` reverses the mapping and returns `Expected<int>`, emitting `StringError` on invalid fixed or regular indices. Error text is built with `formatv(...)`.
- Dependencies/integration/risk notes: this is narrow but format-sensitive code, because MIR YAML must round-trip frame indices correctly across fixed-object and normal object namespaces. The validation logic mixes fixed-object count and total object count arithmetic, so off-by-one mistakes here would surface as parse/load failures rather than silent miscompiles.
