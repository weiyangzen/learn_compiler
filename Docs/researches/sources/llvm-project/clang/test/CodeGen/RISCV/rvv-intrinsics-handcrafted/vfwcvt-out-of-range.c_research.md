# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfwcvt-out-of-range.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfwcvt-out-of-range.c`
Purpose: checks RM immediate diagnostics for widening float-to-int conversions. Important symbols/config: signed `__riscv_vfwcvt_x_f_v_i32m1_rm` and unsigned `__riscv_vfwcvt_xu_f_v_u32m1_rm`, each with `_m`, `_tu`, `_tum`, `_tumu`, `_mu`; source is `vfloat16mf2_t`. Dependencies/integration: validates both type-directed builtin selection and immediate-range enforcement. Risks/study notes: only f16->32-bit conversions are visible here, so other widths depend on separate tests.
