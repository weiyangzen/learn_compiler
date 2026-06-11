# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_adclt.c

Source group: `group-005146-4ecf596bdee1`
Grouped report: `Docs/researches/groups/group-005146-4ecf596bdee1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_adclt.c`
- Purpose: Top-half variant coverage for add-with-carry long, `svadclt*`.
- Important symbols/config: Mirrors `adclb` but expects `llvm.aarch64.sve.adclt.*`; includes scalar `_n_` third-operand broadcasts.
- Dependencies/integration/risks/study notes: Main study value is bottom vs top family distinction for carry long ops. Like `adclb`, coverage is limited to unsigned widths supported by the ACLE surface.
