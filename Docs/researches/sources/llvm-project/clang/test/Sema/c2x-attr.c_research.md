# Research: sources/llvm-project/clang/test/Sema/c2x-attr.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/c2x-attr.c`
Purpose: tiny extension/compatibility test for empty C23 attribute syntax `[[]]`. In C2x mode before C23 compatibility it warns as pre-C23-incompatible; in C17 it warns as a C23 extension. Integration role: parser acceptance and standards-warning coverage for the new attribute syntax.
