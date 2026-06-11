# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_cvtnt.c

Source group: `group-005147-bb29560afda3`
Grouped report: `Docs/researches/groups/group-005147-bb29560afda3_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_cvtnt.c`
Purpose: tests narrowing “convert top half” floating-point intrinsics from `f32->f16` and `f64->f32`. Important symbols/configuration: covers `_m` and `_x` styles, where `_x` takes an `even` vector seed that survives into inactive/even lanes. Dependencies/integration: after predicate conversion, wrappers lower to `llvm.aarch64.sve.fcvtnt.*`; unlike `cvtlt`, the destination vector already exists and the conversion fills only the top/narrowed portion. Risks/study notes: the interesting ABI detail is operand ordering: seed/even destination first, predicate second, source third; this file helps confirm Clang does not treat `_x` as `undef` here.
