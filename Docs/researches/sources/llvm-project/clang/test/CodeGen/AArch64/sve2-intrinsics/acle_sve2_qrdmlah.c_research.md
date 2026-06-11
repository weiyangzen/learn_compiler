# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrdmlah.c

Source group: `group-005151-6dbf77f51f7f`
Grouped report: `Docs/researches/groups/group-005151-6dbf77f51f7f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrdmlah.c`
- Purpose: tests signed saturating rounded doubling multiply-accumulate high builtin `svqrdmlah`.
- Important symbols/configuration: covers vector forms, scalar `_n_*` forms, and lane forms across all signed widths; lane tests hit low/high legal values per element width.
- Dependencies/integration: expects `llvm.aarch64.sve.sqrdmlah.*` and `.lane.*` intrinsics; scalar third operands are broadcast in IR before lowering.
- Risks/study notes: this is a conventional arithmetic-codegen check, unlike `qrdcmlah` which also exercises rotation immediates; it primarily guards builtin naming and widening/overload resolution.
