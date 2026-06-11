# Research: sources/llvm-project/clang/test/CodeGen/2003-11-12-VoidString.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-11-12-VoidString.c`
Purpose: smoke test for casting string literal to `void` as an expression statement. Key code is `((void)"query_newnamebuf");`; integration is side-effect-free constant handling.
