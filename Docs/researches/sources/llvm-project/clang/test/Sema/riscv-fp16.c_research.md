# Research: sources/llvm-project/clang/test/Sema/riscv-fp16.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/riscv-fp16.c`
RISC-V ABI restriction test for `__fp16` in function parameters and return types. It rejects direct `__fp16` arguments/results but allows pointer forms, across declarations, function pointers, typedefs, and old-style definitions. Integration role is target ABI semantic constraints.
