# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfredosum-out-of-range.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfredosum-out-of-range.c`
Purpose: checks RM immediate validation for ordered floating reduction sum intrinsics. Important symbols/config: `__riscv_vfredosum_vs_f32m1_f32m1_rm` and `_m`, `_tu`, `_tum`; reduction uses vector input plus scalar accumulator/result of `vfloat32m1_t`. Dependencies/integration: frontend-only test for reduction builtin signatures emitted by `<riscv_vector.h>`. Risks/study notes: only ordered form and a subset of policy variants are present here; diagnostic wording is intentionally pinned.
