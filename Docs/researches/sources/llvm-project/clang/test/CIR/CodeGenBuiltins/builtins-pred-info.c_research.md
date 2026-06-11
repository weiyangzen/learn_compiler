# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtins-pred-info.c

Source group: `group-005069-63d99f4b9c6a`
Grouped report: `Docs/researches/groups/group-005069-63d99f4b9c6a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtins-pred-info.c`
Purpose: checks optimization-sensitive lowering of branch prediction builtins `__builtin_expect`, `__builtin_expect_with_probability`, and `__builtin_unpredictable`. Important configuration is the explicit `-O0` vs `-O2` matrix, with `CIR-O0-NOT: cir.expect` and `-disable-llvm-passes` for LLVM-side stability; dependencies are `bar()` as a side-effect anchor and branch formation in CIR/LLVM. Integration role: ensures CIR only materializes prediction metadata/ops when optimization enables it; risk/study note: this is intentionally about presence/absence of `cir.expect`, not deeper downstream branch-weight metadata.
