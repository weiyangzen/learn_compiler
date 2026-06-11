# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_eortb.c

Source group: `group-005147-bb29560afda3`
Grouped report: `Docs/researches/groups/group-005147-bb29560afda3_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_eortb.c`
Purpose: companion coverage for `sveortb`, the sibling intrinsic to `eorbt`, again across signed/unsigned widths and scalar third operands. Important symbols/configuration: identical configuration pattern to `eorbt`, so differences are entirely in builtin selection and expected LLVM intrinsic name. Dependencies/integration: lowers to `llvm.aarch64.sve.eortb.*`; scalar wrappers are expanded by broadcast before the call. Risks/study notes: useful mainly as a mapping test, since `eorbt`/`eortb` are visually similar and easy to miswire in the frontend.
