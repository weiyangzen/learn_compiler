# Research: sources/llvm-project/clang/test/Sema/PowerPC/ppc-dmf-mma-builtin-err.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/ppc-dmf-mma-builtin-err.c`
Purpose: feature-gating test for DMF/MMA builtins when `-mma` is disabled. Important symbols are MMA storage types `__dmr2048`, `__dmr1024`, `__vector_pair`, and builtins ranging from `__builtin_mma_dmxvi8gerx4` to `__builtin_dmsha3hash`. Role: checks that new future/MMA builtin families fail early on missing `mma`, `paired-vector-memops`, or `isa-future-instructions`.
