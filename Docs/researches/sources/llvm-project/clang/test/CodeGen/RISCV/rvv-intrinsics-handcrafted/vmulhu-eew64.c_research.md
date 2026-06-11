# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vmulhu-eew64.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vmulhu-eew64.c`
Purpose: explicit-builtin version of 64-bit unsigned multiply-high tests. Important symbols/config: `__riscv_vmulhu_{vv,vx}_u64m*` and masked variants lower to `llvm.riscv.vmulhu*`. Dependencies/integration: confirms named builtins and overloaded builtins share backend lowering. Risks/study notes: duplicates are intentional because header spelling bugs can affect only one API style.
