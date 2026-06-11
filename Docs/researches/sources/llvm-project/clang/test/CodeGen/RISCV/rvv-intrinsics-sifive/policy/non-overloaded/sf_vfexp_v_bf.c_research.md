# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/non-overloaded/sf_vfexp_v_bf.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/non-overloaded/sf_vfexp_v_bf.c`
- Purpose: Policy-aware, non-overloaded bf16 `sf_vfexp` coverage.
- Important symbols/config: Same suffix matrix as the 16/32-bit float files but over `vbfloat16*` types; feature set adds `+zvfbfmin` and `+xsfvfbfexp16e`.
- Dependencies/integration: Ensures bf16-specific policy builtins exist and use the same policy encoding scheme as other `vfexp` families.
- Risks/study notes: Because bf16 support often has separate plumbing, this file is valuable for catching policy-variant omissions rather than wrong LLVM names.
