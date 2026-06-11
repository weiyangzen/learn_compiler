# Research: sources/llvm-project/clang/test/PCH/friend-template.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/friend-template.cpp`
Purpose: regression for friend class templates imported from PCH. Important symbols are `rdar12627738::RecyclerTag`, template `Recycler`, helper `CRN`, and `Recycler<T>::Recycler()`. Dependencies/integration: friend template declarations and later class definitions in separate phases. Risk/study note: simple compile-only friend visibility check.
