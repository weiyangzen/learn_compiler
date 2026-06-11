# Research: sources/llvm-project/clang/test/CodeGen/2009-06-01-addrofknr.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2009-06-01-addrofknr.c`
Purpose: verifies taking the address of a K&R-defined function is accepted, with expected deprecation warning only. Important symbols are `struct funcptr`, `func`, and assignments `fp.func = &func; fp.func = func;`.
