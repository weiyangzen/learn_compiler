# Research: sources/llvm-project/clang/test/Modules/redundant-template-default-arg4.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/redundant-template-default-arg4.cpp`
Purpose: module-map variant of redundant/default-argument mismatch checking for class templates. Important symbols are class templates `A`, `B`, `C` in `foo.h` and conflicting redeclarations in `use.cpp`. Integration role is the same inconsistency detection, but in non-C++20 header-module style.
