# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfwredosum-out-of-range.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfwredosum-out-of-range.c`
Purpose: checks RM immediate diagnostics for widening ordered reduction sum. Important symbols/config: `__riscv_vfwredosum_vs_f16m1_f32m1_rm` and `_m`, `_tu`, `_tum`; vector input is FP16, scalar accumulator/result FP32, mask type `vbool16_t`. Dependencies/integration: verifies widening reduction builtin signatures and immediate rules. Risks/study notes: mask type changes with LMUL, which is a subtle part of declaration generation this file indirectly covers.
