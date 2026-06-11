# Research: sources/llvm-project/clang/test/Modules/redundant-template-default-arg3.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/redundant-template-default-arg3.cpp`
Purpose: validates inconsistency diagnostics when imported defaults from `foo.h` conflict with different defaults from `foo_bad.h`. Important symbols are the same family `v`..`v9`, but with deliberately different type/value/template defaults and consteval helper expressions. Integration role is detailed comparison of template default arguments across module/global definitions.
