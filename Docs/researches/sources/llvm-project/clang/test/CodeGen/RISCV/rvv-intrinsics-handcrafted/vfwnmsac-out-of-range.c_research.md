# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfwnmsac-out-of-range.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfwnmsac-out-of-range.c`
Purpose: negative frontend test for widening negative multiply-subtract-accumulate (`vfwnmsac`) RM operands. Important symbols/config: `__riscv_vfwnmsac_{vv,vf}_f32m1_rm` plus mask/tail variants under `+f +d +v +zfh +zvfh`. Dependencies/integration: covers the last sign/polarity variant in this widening fused-op cluster. Risks/study notes: useful mostly as matrix completeness against sibling files.
