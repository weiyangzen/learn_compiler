# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vmulhu-eew64-overloaded.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vmulhu-eew64-overloaded.c`
Purpose: positive IRGen test for overloaded unsigned high-half multiply on 64-bit elements. Important symbols/config: generic `__riscv_vmulhu` over `u64m1/m2/m4/m8`, `{vv,vx}`, and masked forms; requires `+v`; FileCheck expects `llvm.riscv.vmulhu*` and masked variants with policy literal `3`. Dependencies/integration: covers 64-bit-only availability and overload routing for unsigned-only operands. Risks/study notes: like other EEW=64 files, the main integration rule is feature gating, not algorithmic complexity.
