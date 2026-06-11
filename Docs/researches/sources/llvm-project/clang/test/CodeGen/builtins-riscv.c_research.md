# Research: sources/llvm-project/clang/test/CodeGen/builtins-riscv.c

Source group: `group-005758-d425bb645330`
Grouped report: `Docs/researches/groups/group-005758-d425bb645330_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-riscv.c`
- Purpose: minimal target-specific EH builtin mapping test for RISC-V.
- Important setup: run on both `riscv32` and `riscv64`, then piped through `opt -passes=mem2reg` for stable IR.
- Important symbols: `test_eh_return_data_regno()` checks that `__builtin_eh_return_data_regno(0/1)` becomes volatile stores of register numbers `10` and `11`.
- Dependencies/integration: verifies Clang’s target hook for EH return data registers on RISC-V, independent of ISA width.
- Risks/study notes: tiny file, but useful as a canonical ABI mapping check. The volatile store prevents the constants from disappearing after optimization.
