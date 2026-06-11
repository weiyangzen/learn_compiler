# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cntw.c

Source group: `group-005126-1aaea425d8f6`
Grouped report: `Docs/researches/groups/group-005126-1aaea425d8f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cntw.c`
- Purpose: scalar count-width test for word lanes through `svcntw()` and `svcntw_pat(...)`.
- Important symbols/config: `svcntw()` becomes `llvm.vscale.i64()` shifted left by 2; `svcntw_pat` mixes direct constant returns for small fixed patterns with `llvm.aarch64.sve.cntw(i32 imm)` for general encodings.
- Integration, dependencies, risks, study notes: this complements `cntb/cnth/cntd` and confirms the per-element-size scale factor in CodeGen; study the enum cases because they implicitly document Clang’s current folding policy for vector-length pattern queries.
