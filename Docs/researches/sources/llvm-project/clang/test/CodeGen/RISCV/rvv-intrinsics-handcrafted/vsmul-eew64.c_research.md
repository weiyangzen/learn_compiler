# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vsmul-eew64.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vsmul-eew64.c`
- Purpose: Non-overloaded companion to the EEW64 `vsmul` test, using explicit builtin names like `__riscv_vsmul_vv_i64m1`.
- Symbols/config: Same `riscv64 +v` codegen pipeline; checks the same `llvm.riscv.vsmul{.mask}` intrinsics and the same encoded rounding-mode immediate `0`.
- Integration/risk/study: Useful for isolating failures in explicit builtin definitions versus overloaded dispatch. As with the overloaded file, only one rounding mode is exercised visibly.
