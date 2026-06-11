# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addlt.c

Source group: `group-005146-4ecf596bdee1`
Grouped report: `Docs/researches/groups/group-005146-4ecf596bdee1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addlt.c`
- Purpose: Top-half widening add-long coverage via `svaddlt*`.
- Important symbols/config: Signed and unsigned width chains plus `_n_` forms; FileCheck matches `llvm.aarch64.sve.saddlt/uaddlt.*`.
- Dependencies/integration/risks/study notes: This is the top-half sibling of `addlb`. Maintenance risk is large repetition across these arithmetic-family files, but that repetition is intentional for exhaustive ACLE surface checking.
