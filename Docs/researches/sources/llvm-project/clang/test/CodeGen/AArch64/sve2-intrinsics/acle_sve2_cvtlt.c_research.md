# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_cvtlt.c

Source group: `group-005147-bb29560afda3`
Grouped report: `Docs/researches/groups/group-005147-bb29560afda3_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_cvtlt.c`
Purpose: verifies widening “convert lower half” floating-point intrinsics from `f16->f32` and `f32->f64`. Important symbols/configuration: only `_m` and `_x` predication styles are covered; RUN lines omit `-fclang-abi-compat=latest`, so this is a more minimal CodeGen test. Dependencies/integration: Clang must first convert `svbool_t` to the lane-sized predicate with `llvm.aarch64.sve.convert.from.svbool.*`, then call `llvm.aarch64.sve.fcvtlt.*`; `_x` form uses `undef` inactive lanes while `_m` preserves an explicit inactive vector. Risks/study notes: the key semantic distinction is inactive-lane treatment, and the file documents the exact IR contract Clang uses for masked widening conversions.
