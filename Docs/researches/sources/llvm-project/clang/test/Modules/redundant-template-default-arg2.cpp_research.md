# Research: sources/llvm-project/clang/test/Modules/redundant-template-default-arg2.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/redundant-template-default-arg2.cpp`
Purpose: opposite of the previous test: declarations repeated in the global module after importing module `foo` are rejected as duplicate cross-module declarations. Important symbols are exported `v`, `v2`, `my_array`, `v3` and the matching expected errors in `use.cpp`. Integration role is enforcing module ownership of declarations.
