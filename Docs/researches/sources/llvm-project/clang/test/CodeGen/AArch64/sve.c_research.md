# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve.c

Source group: `group-005146-4ecf596bdee1`
Grouped report: `Docs/researches/groups/group-005146-4ecf596bdee1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve.c`
- Purpose: Sanity test for raw builtin SVE types (`__SVInt8_t`, `__SVFloat32_t`, etc.) in globals and locals, checking stack/global LLVM IR types and alignment.
- Important symbols/config: Global `__SVInt8_t *ptr`; `test_locals` declares signed, unsigned, float, `__SVMfloat8_t`, `__SVBfloat16_t`, and `__SVBool_t`. `CHECK` lines assert exact `<vscale x ...>` layouts and `alloca` alignment.
- Dependencies/integration/risks/study notes: This is low-level frontend type-lowering coverage, not ACLE builtin coverage. Risk is sensitivity to ABI/layout changes for newer element types like `mfloat8`/`bfloat16`. Useful as a baseline map from frontend builtin names to LLVM scalable vector forms.
