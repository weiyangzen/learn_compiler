# Research: sources/llvm-project/clang/test/Parser/ms-if-exists.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/ms-if-exists.cpp`
- Purpose: C++ counterpart for `__if_exists`, including qualified names and class-scope use.
- Key details: uses `MayExist::Type`, top-level/class/member/init-list placements, nested `__if_exists`, and attribute rejection before `__if_exists`.
- Integration/risk/study notes: adds C++ name lookup and class-scope parsing on top of the C behavior.
