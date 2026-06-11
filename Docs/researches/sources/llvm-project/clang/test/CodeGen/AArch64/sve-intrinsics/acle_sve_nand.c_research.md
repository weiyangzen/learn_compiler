# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_nand.c

Source group: `group-005137-68a54b961c49`
Grouped report: `Docs/researches/groups/group-005137-68a54b961c49_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_nand.c`
- Purpose: Minimal regression test for boolean `svnand_b_z`.
- Important symbols/config: Same shared `MODE_ATTR`, `SVE_ACLE_FUNC`, and multi-mode `RUN` matrix as other files.
- Dependencies: `<arm_sve.h>` and `llvm.aarch64.sve.nand.z.nxv16i1`.
- Integration role: Confirms `svbool_t` NAND uses the dedicated predicate intrinsic directly, without mask-width conversion or auxiliary lowering.
- Risks: Coverage is intentionally narrow: only `_b_z` is tested, so merge/undef-style variants or non-boolean overload issues would not be caught here.
- Study notes: Unlike element-typed data intrinsics, predicate-only ops stay in `<vscale x 16 x i1>` form and avoid `convert.from.svbool`.
