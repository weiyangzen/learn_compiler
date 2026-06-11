# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vlte32.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vlte32.c`
- Purpose: Tile-load-like lowering tests for `sf_vlte32_*` on `f32`, `i32`, and `u32`.
- Symbols/config: Requires `+xsfmmbase`; all variants lower to `llvm.riscv.sf.vlte32.i64`.
- Integration/risk/study: Same pattern as the 16-bit file: type-specific frontend names converge to one pointer-based intrinsic, so this mostly protects header-level typing and call ABI.
