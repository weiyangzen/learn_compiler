# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_eorbt.c

Source group: `group-005147-bb29560afda3`
Grouped report: `Docs/researches/groups/group-005147-bb29560afda3_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_eorbt.c`
Purpose: verifies `sveorbt`, one of the ternary XOR-with-bit-permute style SVE2 operations, over signed/unsigned widths and scalar last operands. Important symbols/configuration: same macro harness as `eor3`; feature requirement is `+sve2` rather than separate bitperm flags in this file. Dependencies/integration: checks direct lowering to `llvm.aarch64.sve.eorbt.*`, with `_n_` paths using scalar splat IR. Risks/study notes: the test’s main value is distinguishing this intrinsic from nearby `eortb`; the repetitive width matrix helps catch swapped builtin IDs.
