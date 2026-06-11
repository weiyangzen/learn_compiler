# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfnmsub-out-of-range.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfnmsub-out-of-range.c`
Purpose: negative `-verify` test for frontend range checking of the rounding-mode immediate on RVV `vfnmsub` intrinsics. Important symbols/config: `__riscv_vfnmsub_{vv,vf}_f32m1_rm` plus `_m`, `_tu`, `_tum`, `_tumu`, `_mu`; enabled with `+f +d +v +zfh +zvfh`; every call passes invalid RM `5` and expects `[0, 4]`. Dependencies/integration: depends on `<riscv_vector.h>` exposing these handcrafted builtins and checks Clang Sema before IR generation. Risks/study notes: only upper-bound failure is covered; suffixes encode vector-vector vs vector-scalar and mask/tail-undisturbed policy coverage.
