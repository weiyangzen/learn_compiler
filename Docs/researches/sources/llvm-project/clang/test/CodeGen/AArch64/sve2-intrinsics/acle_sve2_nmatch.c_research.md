# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_nmatch.c

Source group: `group-005150-7e2c2641f240`
Grouped report: `Docs/researches/groups/group-005150-7e2c2641f240_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_nmatch.c`
- Purpose: Verifies predicate-producing `svnmatch_*` comparisons for 8- and 16-bit signed/unsigned types.
- Important symbols/configuration: Standard SVE2 harness, but the return type is `svbool_t`, so predicate-width conversions are visible in checks.
- Dependencies/integration: `s8/u8` lower directly to `llvm.aarch64.sve.nmatch.nxv16i8`; `s16/u16` require `llvm.aarch64.sve.convert.from.svbool` and `convert.to.svbool` around `llvm.aarch64.sve.nmatch.nxv8i16`.
- Risks/study notes: The main study point is predicate ABI handling across element widths. This file is useful when tracing how `svbool_t` is normalized to lane-sized predicates in LLVM IR.
