# Research: sources/llvm-project/clang/test/Sema/riscv-vector-float32-check.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/riscv-vector-float32-check.c`
Equivalent gating for `vfloat32*` requiring `zve32f`. The target only has `zve32x`, so uses of `vfloat32m1_t` and `vfloat32m1x2_t` must fail everywhere.
