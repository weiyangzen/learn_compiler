# Research: sources/llvm-project/clang/test/Sema/riscv-sve-vector-pow-ops.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/riscv-sve-vector-pow-ops.c`
Despite the filename, this is a RISC-V RVV test for `__builtin_elementwise_pow` on `vfloat32mf2_t`. It expects rejection on RVV vectors, again exercising builtin type acceptance boundaries.
