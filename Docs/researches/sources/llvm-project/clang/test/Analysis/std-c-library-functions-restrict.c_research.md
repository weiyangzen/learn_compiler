# Research: sources/llvm-project/clang/test/Analysis/std-c-library-functions-restrict.c

Source group: `group-005046-e97b1e3cfdb4`
Grouped report: `Docs/researches/groups/group-005046-e97b1e3cfdb4_research.md`

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-restrict.c`
Purpose: validates C signature matching respects `restrict` qualifiers for summary lookup. Important symbols are three `__test_restrict_param_*` declarations differing only in qualifiers. Integration role is declaration matching strictness in C.
