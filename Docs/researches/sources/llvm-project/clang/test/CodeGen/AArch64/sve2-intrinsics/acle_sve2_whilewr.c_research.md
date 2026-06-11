# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_whilewr.c

Source group: `group-005156-e4d3e04e2c6b`
Grouped report: `Docs/researches/groups/group-005156-e4d3e04e2c6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_whilewr.c`
- Purpose/config: Mirrors `whilerw` for `svwhilewr_*`, validating write-while predicate generation from pointer pairs.
- Important symbols/deps: Same `SVE_ACLE_FUNC` and `<arm_sve.h>` setup as `whilerw`; expected IR calls `llvm.aarch64.sve.whilewr.{b,h,s,d}.*` plus `convert.to.svbool.*` where needed.
- Integration/risk/study notes: Separating `whilewr` from `whilerw` matters because the names are close and easy to mis-lower in the header or builtins table. The file checks type suffix routing only, not behavioral differences on aliasing or pointer ordering.
