# Research: sources/llvm-project/clang/test/SemaCXX/cxx2a-three-way-comparison.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-three-way-comparison.cpp`
Purpose: early semantic coverage for `operator<=>`, including declaration constraints, rewrites to relational operators, and comparison-category behavior. Important symbols are invalid free/member declarations, `PR44786` redeclaration, `PR44325` rewrite behavior, and `GH137452` defaulted `<=>` deletion on vector members. Integration role is overload validity and rewrite machinery; study the warning/note expectations around deleted defaulted comparisons.
