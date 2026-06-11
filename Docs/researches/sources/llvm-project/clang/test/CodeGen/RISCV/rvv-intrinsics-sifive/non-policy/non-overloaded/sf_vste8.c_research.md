# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vste8.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vste8.c`
- Purpose: `sf_vste8_*` lowering tests for `i8` and `u8`.
- Symbols/config: Requires `+xsfmmbase`; checks `llvm.riscv.sf.vste8.i64`.
- Integration/risk/study: Smallest-width member of the store helper family; useful mainly as a naming/ABI smoke test.
