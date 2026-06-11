# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vfexpa_v.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vfexpa_v.c`
- Purpose: Codegen coverage for SiFive `vfexpa` on `f16` and `f32`, including masked forms.
- Symbols/config: Requires `+xsfvfexpa` with `+zve64f +zvfh`; checks `llvm.riscv.sf.vfexpa{.mask}` across half and float scalable vectors. Masked lowering again carries policy literal `i64 3`.
- Integration/risk/study: This is a broader mixed-precision file than the `vfexp` ones. It is useful for comparing how `vfexpa` and `vfexp` are split across extension gates and intrinsic names.
