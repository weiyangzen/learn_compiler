# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vste8.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vste8.c`
- Purpose: Store-entry lowering tests for 8-bit integer pointers.
- Important symbols/config: Signed/unsigned byte pointers both lower to `llvm.riscv.sf.vste8.i64`.
- Dependencies/integration: Minimal coverage file completing the `vste` width family.
- Risks/study notes: Simple, but useful for catching accidental omission of the smallest width overloads.
