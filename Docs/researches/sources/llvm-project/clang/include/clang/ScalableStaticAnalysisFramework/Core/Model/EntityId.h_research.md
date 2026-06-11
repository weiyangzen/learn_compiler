# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/Model/EntityId.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/Model/EntityId.h`
- Purpose: lightweight opaque entity handle backed by a table index.
- Important symbols: `EntityId`, private `Index`, ordering/equality operators, stream operator.
- Dependencies/integration/risk: only `EntityIdTable`/serialization friends can construct it; cross-table comparison is mechanically allowed but only semantically valid within the same table.
