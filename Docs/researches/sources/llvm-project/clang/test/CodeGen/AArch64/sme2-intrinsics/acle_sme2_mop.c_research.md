# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_mop.c

Source group: `group-005118-f8a01338b748`
Grouped report: `Docs/researches/groups/group-005118-f8a01338b748_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_mop.c`
- Purpose: tests masked outer-product accumulate/subtract ACLE intrinsics `svmopa_*` and `svmops_*` for signed and unsigned 16-bit inputs.
- Important symbols/config: `SVE_ACLE_FUNC` here has a 4-argument concatenation shape; RUN lines require `+sme +sme2`. Each wrapper passes immediate tile selector `3`.
- Dependencies: `<arm_sme.h>`, SME intrinsics `smopa`, `umopa`, `smops`, `umops`, and predicate conversion intrinsics `llvm.aarch64.sve.convert.from.svbool.nxv8i1`.
- Integration role: verifies that `svbool_t` masks are narrowed from scalable 16-lane predicate form to the 8-lane form expected by the element width, before reaching the SME outer-product intrinsic.
- Risks: mask conversion is central; any predicate-lowering or lane-count bug would invalidate these tests. Coverage is limited to `za32` with 16-bit element sources.
- Study notes: this file is a good reference for the frontend pattern “ACLE call with `svbool_t` => explicit `convert.from.svbool` IR + SME call”.
