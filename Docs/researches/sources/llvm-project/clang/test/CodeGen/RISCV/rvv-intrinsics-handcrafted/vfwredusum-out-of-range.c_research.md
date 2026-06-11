# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfwredusum-out-of-range.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfwredusum-out-of-range.c`
Purpose: same as previous file, but for unordered widening reduction sum. Important symbols/config: `__riscv_vfwredusum_vs_f16m1_f32m1_rm` and `_m`, `_tu`, `_tum`. Dependencies/integration: protects a separate builtin family with nearly identical typing but different opcode semantics. Risks/study notes: limited to one width/LMUL combination; paired with `vfwredosum` to distinguish ordered/unordered paths.
