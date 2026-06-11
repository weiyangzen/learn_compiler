# Research: sources/llvm-project/clang/test/CodeGen/2003-08-18-SigSetJmp.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-08-18-SigSetJmp.c`
Purpose: checks lowering of `sigsetjmp` buffer usage on Darwin x86_64. Important symbols are `_JBLEN`, `sigjmp_buf`, `sigsetjmp(B, 1);`; integration role is ABI/builtin library call handling.
