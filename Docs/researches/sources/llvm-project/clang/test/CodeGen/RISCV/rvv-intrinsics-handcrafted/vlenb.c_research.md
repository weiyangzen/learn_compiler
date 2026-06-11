# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vlenb.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vlenb.c`
Purpose: positive IRGen test for the `__riscv_vlenb()` builtin on both RV32 and RV64. Important symbols/config: runs twice with `-triple riscv32` and `riscv64`, expects `llvm.read_register` with metadata `!"vlenb"`, and FileChecks function attributes plus module metadata/ISA strings. Dependencies/integration: ABI- and codegen-sensitive mapping between the RVV builtin and LLVM’s register-read mechanism. Risks/study notes: attribute and metadata checks are brittle but intentional, since this file is guarding exact backend contract details.
