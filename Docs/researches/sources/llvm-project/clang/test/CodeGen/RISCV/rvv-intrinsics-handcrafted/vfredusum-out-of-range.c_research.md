# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfredusum-out-of-range.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfredusum-out-of-range.c`
Purpose: same negative RM validation pattern as above, but for unordered floating reduction sum. Important symbols/config: `__riscv_vfredusum_vs_f32m1_f32m1_rm` plus `_m`, `_tu`, `_tum`; same `+f +d +v +zfh +zvfh` feature set. Dependencies/integration: protects builtin metadata for reduction intrinsics that accept a rounding-mode immediate. Risks/study notes: coverage is intentionally shallow but distinguishes ordered vs unordered reduction families.
