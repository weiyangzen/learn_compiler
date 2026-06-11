# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrdmlsh.c

Source group: `group-005151-6dbf77f51f7f`
Grouped report: `Docs/researches/groups/group-005151-6dbf77f51f7f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrdmlsh.c`
- Purpose: validates signed saturating rounded doubling multiply-subtract high builtin `svqrdmlsh`.
- Important symbols/configuration: same coverage shape as `qrdmlah`: vector, scalar `_n_*`, and lane forms for `s8/s16/s32/s64`.
- Dependencies/integration: checks mapping to `llvm.aarch64.sve.sqrdmlsh.*` and `.lane.*`; scalar forms again expose Clang’s broadcast lowering.
- Risks/study notes: mainly distinguishes subtract-high from accumulate-high intrinsic selection; success-only coverage means frontend constraint enforcement is not visible.
