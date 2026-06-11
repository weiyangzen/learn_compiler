# Research: sources/llvm-project/clang/test/CodeGen/2003-10-29-AsmRename.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-10-29-AsmRename.c`
Purpose: verifies `__asm__` renaming redirects references correctly even when another C symbol shares the target asm name. Important symbols are `Func` asm-renamed to `Func64`, real `Func64`, and `test()` calls; risk is wrong call target or duplicate symbol generation.
