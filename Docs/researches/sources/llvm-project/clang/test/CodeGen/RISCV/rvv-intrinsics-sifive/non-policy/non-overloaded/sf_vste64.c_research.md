# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vste64.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vste64.c`
- Purpose: `sf_vste64_*` lowering tests for `f64`, `i64`, and `u64`.
- Symbols/config: Requires `+xsfmmbase`; all wrappers lower to `llvm.riscv.sf.vste64.i64`.
- Integration/risk/study: Complements the 64-bit load/store tile helper coverage. The checked IR remains uniform across signedness and fp/integer domains.
