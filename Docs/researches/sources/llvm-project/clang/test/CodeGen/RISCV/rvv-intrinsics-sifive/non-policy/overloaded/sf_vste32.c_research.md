# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vste32.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vste32.c`
- Purpose: Store-entry lowering tests for 32-bit pointee types.
- Important symbols/config: `float*`, `int32_t*`, `uint32_t*` all map to `llvm.riscv.sf.vste32.i64`.
- Dependencies/integration: Same `+xsfmmbase` path.
- Risks/study notes: Another pointer-overload test; IR type erasure means only Clang-side overload selection is under test.
