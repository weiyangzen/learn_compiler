# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-vls-shift-ops.c

Source group: `group-005711-8f3bb97e96e2`
Grouped report: `Docs/researches/groups/group-005711-8f3bb97e96e2_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-vls-shift-ops.c`
This test covers vector-vector and vector-scalar shift lowering for signed and unsigned fixed-length RVV types, checking `shl`, signed `ashr`, and unsigned `lshr` across 8/16/32/64-bit lanes. The most useful study point is the scalar-splat path: small scalar shift counts are promoted to `i32` and truncated back before shifting, and the `*_rsplat`/`*_lsplat` helpers separately verify `a << b` versus `b << a`; risk-wise, it does not probe C undefined behavior for bad shift counts, only the emitted IR shape.
