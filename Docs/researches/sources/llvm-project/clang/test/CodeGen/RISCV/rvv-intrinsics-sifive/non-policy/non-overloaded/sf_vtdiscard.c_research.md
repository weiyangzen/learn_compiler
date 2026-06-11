# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vtdiscard.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vtdiscard.c`
- Purpose: Minimal codegen test for the zero-argument side-effect builtin `__riscv_sf_vtdiscard`.
- Symbols/config: Requires `+xsfmmbase`; expects a direct call to `llvm.riscv.sf.vtdiscard()`.
- Integration/risk/study: This is a pure presence/selection check for a side-effect intrinsic. There is no type matrix or operand encoding here.
