# Research: sources/llvm-project/clang/test/CodeGen/libcalls.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/libcalls.c`
Purpose: verifies builtin lowering of `sqrt*`, `pow*`, `fma*`, and several math functions to either libcalls or LLVM intrinsics depending on `-fmath-errno` and fast-math settings. `test_sqrt`, `test_pow`, `test_fma`, and `test_builtins` are the anchors; checks also assert resulting declaration attributes. Dependencies are i386 target, errno policy, and fast-math flags. Integration role: central regression test for libcall-vs-intrinsic selection plus attribute quality. Risk/study note: `-fmath-errno` forces libcalls for errno-observable functions; fast math adds flags like `reassoc`/`afn`.
