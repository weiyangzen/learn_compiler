# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vsettnt.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vsettnt.c`
- Purpose: Configuration-lowering coverage for `sf_vsettnt`.
- Symbols/config: Same feature set and same checked intrinsic family `llvm.riscv.sf.vsettnt.i64` as the previous file; wrappers cover the visible SEW/width matrix.
- Integration/risk/study: Read alongside `sf_vsettn.c` to understand whether the frontend intentionally exposes two builtin spellings for the same intrinsic entry point.
