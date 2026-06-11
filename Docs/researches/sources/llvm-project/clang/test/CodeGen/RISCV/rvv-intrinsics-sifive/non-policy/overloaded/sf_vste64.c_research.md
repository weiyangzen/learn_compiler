# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vste64.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vste64.c`
- Purpose: Store-entry lowering tests for 64-bit element width.
- Important symbols/config: `double*`, `int64_t*`, `uint64_t*` all lower to `llvm.riscv.sf.vste64.i64`.
- Dependencies/integration: Same base extension dependency as the rest of the `vste` family.
- Risks/study notes: Paired with `sf_vlte64.c` to show consistent width-based API shape for tile memory operations.
