# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/zvfhmin-error.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/zvfhmin-error.c`
- Purpose: Feature-gating test for half-precision RVV arithmetic, proving `__riscv_vfadd` on `f16` needs `zvfh`, not just `zvfhmin`.
- Symbols/config: Positive run uses `+v +zvfh` and checks lowering to `llvm.riscv.vfadd.nxv4f16`; negative run uses `+v +zvfhmin` only and expects the diagnostic “builtin requires at least one of the following extensions: zvfh”.
- Integration/risk/study: This is a compact but important extension-availability regression. It checks both working codegen and failure messaging in one file.
