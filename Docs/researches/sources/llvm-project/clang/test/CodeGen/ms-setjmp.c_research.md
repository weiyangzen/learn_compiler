# Research: sources/llvm-project/clang/test/CodeGen/ms-setjmp.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-setjmp.c`
Purpose: checks target-specific lowering of `_setjmp`/`_setjmpex` on Windows. `test_setjmp` and `test_setjmpex` show i386 redirecting to `_setjmp3(..., 0)`, x64 passing `llvm.frameaddress`, and AArch64 passing `llvm.sponentry` to `_setjmpex`. Integration role is builtin-style call rewriting despite normal declarations; risk is wrong helper symbol or missing hidden context arg.
