# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vget-index-out-of-range.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vget-index-out-of-range.c`
Purpose: negative Sema test for `vget` index rules. Important symbols/config: first checks non-constant rejection for `__riscv_vget_v_i8m2_i8m1(src, index)`, then many explicit `__riscv_vget_v_*` forms over signed, unsigned, float, and one tuple-like `i32m1x2` source, each with an out-of-range literal. Dependencies/integration: exercises constant-expression and lane-group range validation driven by source/destination LMUL ratios in `<riscv_vector.h>`. Risks/study notes: only upper-bound failures are covered, but the file is the main visible map of valid segment counts for `vget`.
