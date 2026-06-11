# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-p10-mma-builtin-err.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-p10-mma-builtin-err.c`
This is a minimal negative feature-gating test for P10 MMA builtins. Under `target("no-mma")`, `test_mma` uses `__builtin_mma_xxmtacc` and `__builtin_mma_pmxvf64ger`, and both must complain that `mma,paired-vector-memops` are required. Its role is guarding precise diagnostic requirements for a small but important builtin subset.
