# Research: sources/llvm-project/clang/test/Modules/misplaced-1.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/misplaced-1.cpp`
Purpose/role: checks module imports triggered by includes are rejected inside a namespace scope. Important symbols/configuration: `namespace N1 { #include "dummy.h" }` with expected note/error pair. Dependencies/integration: `%S/Inputs/dummy.h` causes a module import under implicit maps. Risks/study notes: one of several placement diagnostics making import location rules explicit.
