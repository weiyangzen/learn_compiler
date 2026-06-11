# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addwt.c

Source group: `group-005146-4ecf596bdee1`
Grouped report: `Docs/researches/groups/group-005146-4ecf596bdee1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addwt.c`
- Purpose: Top-half variant of wide-accumulate add, `svaddwt*`.
- Important symbols/config: Same width ladder and scalar `_n_` coverage as `addwb`, but FileCheck expects `llvm.aarch64.sve.saddwt/uaddwt.*`.
- Dependencies/integration/risks/study notes: Integration value is opcode discrimination for top-half selection while preserving mixed-width signatures. Best studied as the direct sibling of `addwb`.
