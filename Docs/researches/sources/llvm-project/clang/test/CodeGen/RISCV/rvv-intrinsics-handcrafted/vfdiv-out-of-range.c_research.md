# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfdiv-out-of-range.c

Source group: `group-005707-a5e7af484d53`
Grouped report: `Docs/researches/groups/group-005707-a5e7af484d53_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfdiv-out-of-range.c`
Purpose: verifies RM range checking for floating-point divide intrinsics. It mirrors `vfadd` but for division operations.

Important symbols/configuration: uses `__riscv_vfdiv_*_f32m1_rm*` with illegal RM `5`, expecting `[0, 4]`, across vv/vf and masked/tail-policy forms. The test is syntax-only and depends on RVV plus FP/half support.

Dependencies/integration role: part of the uniform FP intrinsic semantic suite. It ensures operation-specific entrypoints still share the same RM validation behavior.

Risks/study notes: division’s arithmetic semantics are irrelevant here; only API validation is tested. This file is mostly a regression net for generated builtin descriptors.
