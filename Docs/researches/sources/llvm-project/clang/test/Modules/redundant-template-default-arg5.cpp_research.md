# Research: sources/llvm-project/clang/test/Modules/redundant-template-default-arg5.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/redundant-template-default-arg5.cpp`
Purpose: no-diagnostics regression ensuring an inline variable template default parameter from a textual header can be seen both directly and via a module without conflict. Important symbol is `template <typename t1 = void> inline constexpr bool inl = false;`. Integration role is merging the same default argument through textual include plus module import.
