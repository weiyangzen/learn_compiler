# Research: sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/Registries/MockSerializationFormat.cpp

Source group: `group-006126-62e334545217`
Grouped report: `Docs/researches/groups/group-006126-62e334545217_research.md`

## `sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/Registries/MockSerializationFormat.cpp`
- Purpose: test-only `SerializationFormat` implementation backed by a directory manifest plus one `.special` file per analysis.
- Important symbols: constructor loads all `FormatInfo` registry entries into `FormatInfos`; `readTUSummary()` reads `analyses.txt`, dispatches deserializers, and always maps deserialized summaries onto a synthetic entity `"c:@F@foo"`; `writeTUSummary()` emits one file per summary name and a manifest.
- Dependencies: SSAF `SerializationFormat`, `TUSummary`, `LUSummary`, encoding types, LLVM registry, filesystem, `MemoryBuffer`, `raw_fd_ostream`.
- Integration role: supplies deterministic lightweight serialization for registry/unit tests without touching production JSON machinery. It also registers itself in `SerializationFormatRegistry` via `RegisterFormat`.
- Risks: only `TUSummary` read/write is implemented; all other summary types call `llvm_unreachable()`. For a given summary name, multiple entity summaries would overwrite the same output file because the filename is per-analysis, not per-entity.
- Study notes: duplicate `FormatInfo` registration is fatal at construction. Manifest order is derived from a `std::set<SummaryName>`, so output ordering is sorted by `SummaryName`.
