# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vlte64.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vlte64.c`
- Purpose: `sf_vlte64_*` lowering tests for `f64`, `i64`, and `u64`.
- Symbols/config: Requires `+xsfmmbase`; checks the common intrinsic `llvm.riscv.sf.vlte64.i64`.
- Integration/risk/study: Useful for confirming 64-bit pointer element forms exist and lower cleanly. As with other `vlte` files, no actual memory semantics are tested.
