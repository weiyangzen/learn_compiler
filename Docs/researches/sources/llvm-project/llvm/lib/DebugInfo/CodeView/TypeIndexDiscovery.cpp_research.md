# Research: sources/llvm-project/llvm/lib/DebugInfo/CodeView/TypeIndexDiscovery.cpp

Source group: `group-006321-3ba6f559a7ab`
Grouped report: `Docs/researches/groups/group-006321-3ba6f559a7ab_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/TypeIndexDiscovery.cpp`
- Purpose: discovers type/index references embedded inside serialized CodeView type and symbol records without fully deserializing them.
- Important symbols: many small layout decoders (`handleFieldList`, `handleMethodOverloadList`, `handlePointer`, etc.) populate `TiReference {Kind, Offset, Count}` spans; overloaded `discoverTypeIndices` functions expose results as either reference metadata or resolved `TypeIndex` values for `CVType` or `CVSymbol`.
- Dependencies / integration / risks: this is performance-critical glue for hashing and merging, but it hardcodes many byte offsets and record layouts. Unknown symbol kinds return `false`; unsupported or layout-changed record kinds can silently reduce deduplication/remapping quality.
