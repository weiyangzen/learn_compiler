# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_bsl1n.c

Source group: `group-005147-bb29560afda3`
Grouped report: `Docs/researches/groups/group-005147-bb29560afda3_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_bsl1n.c`
Purpose: regression coverage for `svbsl1n`, the “bitwise select with first negated input” SVE2 family. Important symbols/configuration: same macro pattern and `+sve2` RUN matrix as nearby files; functions span signed/unsigned widths plus scalar-last-operand overloads. Dependencies/integration: checks direct lowering to `llvm.aarch64.sve.bsl1n.*`; scalar forms again materialize a vector splat before the call. Risks/study notes: this is largely a dispatch/typing test, so likely failure modes are wrong builtin-to-intrinsic mapping or incorrect mangling under C++/overloaded forms.
