# Research: sources/llvm-project/llvm/include/llvm/IR/ModuleSummaryIndexYAML.h

Source group: `group-006216-c3638583c681`
Grouped report: `Docs/researches/groups/group-006216-c3638583c681_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/ModuleSummaryIndexYAML.h`
Purpose: YAML serialization/deserialization layer for a subset of `ModuleSummaryIndex`, primarily for summaries, type-id devirt state, and CFI symbol sets.

- Important symbols: `ScalarEnumerationTraits` and `MappingTraits` for `TypeTestResolution`, `WholeProgramDevirtResolution`, `FunctionSummary::VFuncId`, `FunctionSummary::ConstVCall`, and `TypeIdSummary`.
- `GlobalValueSummaryYaml` is a flattened transport struct covering common summary flags plus alias/function-specific payloads (`Aliasee`, `Refs`, type tests, virtual call metadata).
- `CustomMappingTraits<GlobalValueSummaryMapTy>` reconstructs summary nodes keyed by GUID, creates placeholder `ValueInfo` entries on demand, and performs a second-phase `fixAliaseeLinks()` to reconnect alias targets after all summaries load.
- Integration role: bridges textual YAML testing/debugging with in-memory ThinLTO structures. The `MappingTraits<ModuleSummaryIndex>` specialization also round-trips `TypeIdMap`, `WithGlobalValueDeadStripping`, and CFI defs/decls.
- Dependencies: tightly coupled to `ModuleSummaryIndex.h` internals via friendship and direct access to `index.GlobalValueMap`, `TypeIdSaver`, and flags.
- Risks: intentionally incomplete format coverage (“FIXME: Add YAML mappings for the rest”); deserialization defaults many omitted fields, uses `/*IsAnalysis=*/false`/`HaveGVs=false` assumptions, and currently reconstructs only function and alias summaries, not full per-module richness.
- Study notes: the key parsing logic for maps converts YAML keys from strings to integer GUIDs or comma-separated argument vectors; malformed keys surface as `io.setError(...)`.
