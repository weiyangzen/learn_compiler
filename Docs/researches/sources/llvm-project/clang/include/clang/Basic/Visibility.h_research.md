# Research: sources/llvm-project/clang/include/clang/Basic/Visibility.h

Source group: `group-004794-86250128c0b8`
Grouped report: `Docs/researches/groups/group-004794-86250128c0b8_research.md`

## `sources/llvm-project/clang/include/clang/Basic/Visibility.h`
- Purpose: defines visibility kinds and `LinkageInfo`, the compact carrier for linkage plus visibility state.
- Important symbols/configuration: `Visibility` enum has hidden/protected/default; `LinkageInfo` packs `Linkage`, `Visibility`, and “explicitness” into bitfields and provides merge helpers for linkage, external visibility, and visibility.
- Dependencies/integration: depends on `Linkage.h`, `llvm::to_underlying`, and assertions; this is a core semantic bookkeeping type for declaration visibility and linkage propagation.
- Risks/study notes: merge semantics are intentionally one-way for visibility (“never increase”); any caller expecting later declarations to widen visibility will be wrong.
