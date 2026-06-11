# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrdmulh.c

Source group: `group-005151-6dbf77f51f7f`
Grouped report: `Docs/researches/groups/group-005151-6dbf77f51f7f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrdmulh.c`
- Purpose: tests signed saturating rounded doubling multiply-high builtin `svqrdmulh`.
- Important symbols/configuration: includes vector, scalar `_n_*`, and lane forms for all signed widths; lane indices cover legal extremes (`7`, `3`, `1` where applicable).
- Dependencies/integration: asserts lowering to `llvm.aarch64.sve.sqrdmulh.*` and `.lane.*`; scalar variants use explicit splat IR construction.
- Risks/study notes: complements `qdmulh.c` by covering rounded instead of unrounded multiply-high; together they are a clear reference for the `sqdmulh` vs `sqrdmulh` LLVM intrinsic split.
