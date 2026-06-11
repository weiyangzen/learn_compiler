# Research: sources/llvm-project/clang/test/Modules/misplaced-3.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/misplaced-3.cpp`
Purpose/role: same misplaced-import rule, but for class scope. Important symbols/configuration: `class C1 { #include "dummy.h" }`. Dependencies/integration: `%S/Inputs/dummy.h`. Risks/study notes: another scope-specific diagnostic path.
