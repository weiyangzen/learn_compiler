# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-p10-paired-vec-memops-builtin-err.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-p10-paired-vec-memops-builtin-err.c`
This negative test disables only `paired-vector-memops` and then exercises both paired VSX builtins and MMA builtins. The important symbols are `__builtin_vsx_assemble_pair`, `__builtin_vsx_disassemble_pair`, `__builtin_vsx_lxvp`, `__builtin_vsx_stxvp`, `__builtin_mma_xxmtacc`, and `__builtin_mma_pmxvf64ger`; all must emit the right feature errors. It ties paired-vector memory ops and MMA together at the diagnostic layer.
