# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_mm_e5m2_e4m3.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_mm_e5m2_e4m3.c`
- Purpose: Matrix-multiply codegen test for the reversed `e5m2`/`e4m3` operand format combination.
- Symbols/config: Same `+xsfmm32a8f` setup; checks `llvm.riscv.sf.mm.e5m2.e4m3.i64.nxv64i8`.
- Integration/risk/study: Together with the neighboring files, this ensures each operand-format permutation gets a distinct builtin and intrinsic spelling.
