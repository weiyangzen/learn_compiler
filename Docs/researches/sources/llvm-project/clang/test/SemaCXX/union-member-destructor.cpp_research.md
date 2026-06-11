# Research: sources/llvm-project/clang/test/SemaCXX/union-member-destructor.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/union-member-destructor.cpp`
- Purpose: verifies destructor instantiation behavior for union members during constructor initialization and delegating constructors.
- Important symbols/config: three variants (`t1`, `t2`, `t3`) with `VSX<int>` destructor containing a failing `static_assert`, embedded in union members or anonymous structs.
- Dependencies/integration: covers lifetime / active-member semantics and whether construction triggers the need for a union-member destructor.
- Risks/study notes: the `t1` delegating-constructor comment shows the subtlety: not every constructor path should spur the same destructor-instantiation timing.
