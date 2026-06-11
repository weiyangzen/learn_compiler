# Research: sources/llvm-project/clang/test/CodeGen/target-builtin-noerror.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/target-builtin-noerror.c`
Purpose: positive coverage for target-attributed x86 builtins and builtin CPU feature/string recognition. `bar` and `qq_avx` use AVX-only intrinsics legally inside `target("avx")` functions, `qq` demonstrates runtime dispatch to an AVX version, `fma_1`–`fma_3` check allowed feature sets for one builtin, and the large `verifyfeaturestrings` / `verifycpustrings` lists lock accepted spellings. Risk is frontend rejecting valid names or misclassifying feature combinations.
