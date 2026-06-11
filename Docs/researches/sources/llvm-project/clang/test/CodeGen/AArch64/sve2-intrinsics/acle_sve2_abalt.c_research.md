# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_abalt.c

Source group: `group-005146-4ecf596bdee1`
Grouped report: `Docs/researches/groups/group-005146-4ecf596bdee1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_abalt.c`
- Purpose: Companion to `abalb`, validating top-half widening absolute-difference-accumulate via `svabalt*`.
- Important symbols/config: Same macro/run harness as other ACLE tests; checks `llvm.aarch64.sve.sabalt/uabalt.*` and scalar `_n_` broadcasts.
- Dependencies/integration/risks/study notes: Integration value is distinguishing top-half lowering from bottom-half lowering while preserving overload behavior in C and C++. Risk is accidental duplication drift with `abalb`; study these two together to understand lane-half selection families.
