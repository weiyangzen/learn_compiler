# Research: sources/llvm-project/llvm/lib/DebugInfo/CodeView/TypeStreamMerger.cpp

Source group: `group-006321-3ba6f559a7ab`
Grouped report: `Docs/researches/groups/group-006321-3ba6f559a7ab_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/TypeStreamMerger.cpp`
- Purpose: merges CodeView type and item streams by remapping referenced indices, deduplicating records, and optionally using either local or global hashing.
- Important symbols: internal `TypeStreamMerger` maintains `IndexMap`, destination builders, temporary remap storage, `CurIndex`, second-pass state, and optional `PCHMergerInfo`. Entry points cover local/global hashing for type-only, id-only, or combined streams. Core flow is `doit -> remapAllTypes -> remapType -> remapIndices`; unresolved forward references produce `Untranslated` and trigger additional passes.
- Dependencies / integration / risks: integrates `TypeIndexDiscovery`, `TypeDeserializer`, `GlobalTypeTableBuilder`, `MergingTypeTableBuilder`, and PCH end-record handling (`LF_ENDPRECOMP`). Major subtleties: CodeView streams are assumed mostly topologically ordered, but MASM-style disorder is handled by repeated passes; if unresolved references stop decreasing, it reports a cycle/corrupt graph. Remapping failure returns empty data for that record in local-hash mode, so careful reading of `IndexMap` semantics matters.
