# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_eor3.c

Source group: `group-005147-bb29560afda3`
Grouped report: `Docs/researches/groups/group-005147-bb29560afda3_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_eor3.c`
Purpose: regression test for three-input XOR `sveor3` across signed/unsigned widths and scalar-third-operand forms. Important symbols/configuration: standard SVE2 RUN matrix with overloaded/non-overloaded names; `_n_` variants exercise scalar broadcast. Dependencies/integration: vector forms lower directly to `llvm.aarch64.sve.eor3.*`; scalar forms first synthesize a full vector splat in IR. Risks/study notes: because `eor3` is type-agnostic at the IR level, this file mainly guards correct frontend builtin typing and consistent scalar expansion.
