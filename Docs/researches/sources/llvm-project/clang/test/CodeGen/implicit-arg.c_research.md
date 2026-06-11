# Research: sources/llvm-project/clang/test/CodeGen/implicit-arg.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/implicit-arg.c`
Purpose: non-crash/compatibility test for calling a K&R-style static declaration with no prototype and then defining it with an explicit parameter. Symbols are `bar` and `foo`. Dependencies are old C implicit-argument rules and warning suppression via `-Wno-error=return-type`. Integration role is legacy C compatibility, with the visible risk being mismatched call/definition handling.
