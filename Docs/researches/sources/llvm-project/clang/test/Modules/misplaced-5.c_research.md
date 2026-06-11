# Research: sources/llvm-project/clang/test/Modules/misplaced-5.c

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/misplaced-5.c`
Purpose/role: C version of misplaced-import diagnostics inside a struct definition. Important symbols/configuration: `struct S1 { #include "dummy.h" }`. Dependencies/integration: `%S/Inputs/dummy.h`. Risks/study notes: confirms this restriction is language-independent.
