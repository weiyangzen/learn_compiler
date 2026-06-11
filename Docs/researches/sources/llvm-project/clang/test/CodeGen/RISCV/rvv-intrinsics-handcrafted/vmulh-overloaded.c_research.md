# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vmulh-overloaded.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vmulh-overloaded.c`
Purpose: positive IRGen test for overloaded `vmulh` on non-64-bit integer element widths available with `+zve32x`. Important symbols/config: generic `__riscv_vmulh` is exercised for signed `i8`, `i16`, and `i32` LMUL families in `{vv,vx}` and masked forms; checks lowering to `llvm.riscv.vmulh*`. Dependencies/integration: demonstrates overloaded dispatch based on vector/scalar types and mask type matching LMUL. Risks/study notes: there is no EEW=64 here by design; masked calls always check the extra policy literal `3`, which is part of the backend calling convention.
