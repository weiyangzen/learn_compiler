# Research: sources/llvm-project/clang/test/Sema/riscv-interrupt-attr.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/riscv-interrupt-attr.c`
Base RISC-V `interrupt` attribute suite. It validates supported `"machine"`/`"supervisor"`/default modes, repeated attributes, function-only and `void`/no-parameter requirements, bad string/type arguments, invalid multi-kind combinations, and IR lowering. Integration role is default attribute normalization plus semantic checks.
