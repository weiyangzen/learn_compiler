# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_mm_s_u.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_mm_s_u.c`
- Purpose: Mixed signed/unsigned integer matrix-multiply lowering test.
- Symbols/config: `+xsfmm32a8i`; checks `llvm.riscv.sf.mm.s.u.i64.nxv64i8.nxv64i8`.
- Integration/risk/study: Confirms that mixed signedness produces a distinct builtin/intrinsic route even though the low-level vector element IR type is still `i8`.
