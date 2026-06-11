# Research: sources/llvm-project/clang/test/Modules/misplaced-2.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/misplaced-2.cpp`
Purpose/role: same misplaced-import rule, but for function scope. Important symbols/configuration: `void func1() { #include "dummy.h" }` with expected error. Dependencies/integration: `%S/Inputs/dummy.h`. Risks/study notes: ensures parser/sema reject import-in-function even when introduced indirectly by include.
