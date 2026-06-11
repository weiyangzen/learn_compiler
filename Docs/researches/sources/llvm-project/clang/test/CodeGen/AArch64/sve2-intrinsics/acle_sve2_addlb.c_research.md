# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addlb.c

Source group: `group-005146-4ecf596bdee1`
Grouped report: `Docs/researches/groups/group-005146-4ecf596bdee1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addlb.c`
- Purpose: Tests widening add-long bottom intrinsics `svaddlb*`.
- Important symbols/config: Signed/unsigned matrices for `8->16`, `16->32`, `32->64`, plus scalar `_n_` forms. FileCheck uses `llvm.aarch64.sve.saddlb/uaddlb.*`.
- Dependencies/integration/risks/study notes: This is straightforward widening arithmetic coverage and a common reference pattern for half-select intrinsics. Study together with `addlt` for bottom/top distinction and with `addwb` for “wide add into existing accumulator” semantics.
