# Research: sources/llvm-project/clang/test/CodeGen/2009-05-22-callingconv.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2009-05-22-callingconv.c`
Purpose: checks combined `regparm(3)` and `stdcall` on a K&R-style function preserve x86 stdcall call lowering. Important symbol is `re_string_construct`; integration is calling convention emission.
