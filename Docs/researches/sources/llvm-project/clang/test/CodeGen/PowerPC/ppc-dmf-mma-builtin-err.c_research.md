# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-dmf-mma-builtin-err.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-dmf-mma-builtin-err.c`
This is a feature-gating negative test for future/DMF MMA builtins. `test_mma` uses `__dmr2048`, `__dmr1024`, `__vector_pair`, and many `__builtin_mma_*`/`__builtin_dm*` routines under `target("no-mma")`, and the checks distinguish builtins needing `mma,paired-vector-memops` from those additionally requiring `isa-future-instructions`. It integrates target attributes with builtin availability; the risk is per-builtin feature strings getting out of sync.
