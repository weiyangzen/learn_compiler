# Research: sources/llvm-project/clang/lib/Analysis/FlowSensitive/RecordOps.cpp

Source group: `group-004846-d120b45cec9a`
Grouped report: `Docs/researches/groups/group-004846-d120b45cec9a_research.md`

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/RecordOps.cpp`
- Purpose: implements record copy/equality utilities over modeled fields and synthetic fields.
- Important symbols: `copyField`, `copySyntheticField`, `copyRecord`, `recordsEqual`.
- Dependencies: `Environment`, `DataflowAnalysisContext` modeled/synthetic field metadata, `RecordStorageLocation`, and AST inheritance/type queries.
- Integration role: shared utility for models/environments that need to propagate record state across assignments, copies, or cached return objects while respecting field modeling.
- Risks/study notes: `copyRecord()` has nuanced handling for base/derived compatibility and only copies intersecting modeled fields depending on source/destination shape. Equality is pointer/value equality of modeled substructure, not semantic deep equivalence beyond tracked state.
