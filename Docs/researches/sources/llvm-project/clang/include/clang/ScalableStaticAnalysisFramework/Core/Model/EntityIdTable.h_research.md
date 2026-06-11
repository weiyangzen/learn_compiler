# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/Model/EntityIdTable.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/Model/EntityIdTable.h`
- Purpose: interns `EntityName` values and returns stable `EntityId`s.
- Important symbols: `getId`, `contains`, `forEach`, `count`, backing `std::map<EntityName, EntityId> Entities`.
- Dependencies/integration/risk: never deletes entries, so IDs are append-only; iteration order follows `EntityName` ordering, not insertion order, despite comments calling order unspecified.
