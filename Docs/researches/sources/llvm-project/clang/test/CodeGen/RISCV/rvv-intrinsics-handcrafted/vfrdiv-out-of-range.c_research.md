# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfrdiv-out-of-range.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfrdiv-out-of-range.c`
Purpose: validates RM immediate diagnostics for `vfrdiv` vector/scalar reverse-divide builtins. Important symbols/config: `__riscv_vfrdiv_vf_f32m1_rm` and masked/tail-policy variants; same `-fsyntax-only -verify` setup with `+f +d +v +zfh +zvfh`. Dependencies/integration: exercises the Clang builtin declaration metadata that marks the RM operand as an immediate in `[0,4]`. Risks/study notes: narrow surface area, but it systematically covers all policy forms for one element/LMUL combination.
