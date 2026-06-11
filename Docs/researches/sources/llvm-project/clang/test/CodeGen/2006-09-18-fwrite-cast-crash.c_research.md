# Research: sources/llvm-project/clang/test/CodeGen/2006-09-18-fwrite-cast-crash.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2006-09-18-fwrite-cast-crash.c`
Purpose: compile-only regression for casting `fwrite` to an incompatible function-pointer type. Key code performs a casted tail call expression; risk is function pointer cast handling.
