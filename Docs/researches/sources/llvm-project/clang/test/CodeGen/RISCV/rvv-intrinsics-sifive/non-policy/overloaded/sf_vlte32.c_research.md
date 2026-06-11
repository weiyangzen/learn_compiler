# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vlte32.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vlte32.c`
- Purpose: Overloaded load-entry tests for 32-bit base element size.
- Important symbols/config: Uses `float*`, `int32_t*`, `uint32_t*`; all lower to `llvm.riscv.sf.vlte32.i64`.
- Dependencies/integration: Depends only on `+xsfmmbase`.
- Risks/study notes: Confirms the API is width-based, not signedness-based, once it reaches LLVM.
