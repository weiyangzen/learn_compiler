# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vsettm.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vsettm.c`
- Purpose: Same style of configuration-lowering coverage, but for `sf_vsettm`.
- Symbols/config: Requires `+xsfmmbase +zve64x`; checks `llvm.riscv.sf.vsettm.i64` with the same visible SEW/width encoding matrix as `sf_vsettk`.
- Integration/risk/study: The main value is distinguishing the builtin family name and intrinsic name from the otherwise similar immediate encodings in adjacent files.
