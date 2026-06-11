# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vlte8.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vlte8.c`
- Purpose: `sf_vlte8_*` lowering tests for `i8` and `u8`.
- Symbols/config: Requires `+xsfmmbase`; both wrappers lower to `llvm.riscv.sf.vlte8.i64`.
- Integration/risk/study: This is the smallest-width member of the same load-family pattern. The signed/unsigned distinction is frontend-only at the checked IR level.
