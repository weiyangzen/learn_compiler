# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vfexp_v_32.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vfexp_v_32.c`
- Purpose: `vfexp` lowering coverage for `float32` vector types, unmasked and masked.
- Symbols/config: Requires `+xsfvfexp32e` with `+zve64x +zve32f`; checks `llvm.riscv.sf.vfexp{.mask}` on `nxv1f32` through `nxv16f32`.
- Integration/risk/study: This mirrors the 16-bit file but under a different extension gate and vector-width set. Together they show the builtin family is split by element width, not just by type suffix.
