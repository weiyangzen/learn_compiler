# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_mm_u_s.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_mm_u_s.c`
- Purpose: Mixed unsigned/signed matrix-multiply lowering in the opposite operand order.
- Symbols/config: `+xsfmm32a8i`; checks `llvm.riscv.sf.mm.u.s.i64.nxv64i8.nxv64i8`.
- Integration/risk/study: The neighboring `s_u` and `u_s` files together matter because operand order is part of the exposed ABI surface.
