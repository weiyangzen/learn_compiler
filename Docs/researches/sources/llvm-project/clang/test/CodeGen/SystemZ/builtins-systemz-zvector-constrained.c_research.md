# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector-constrained.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector-constrained.c`
Purpose: Strict-FP codegen and asm coverage for high-level `vecintrin.h` zvector APIs on z13. Important symbols are grouped `test_core`, `test_compare`, and `test_float`; checks mix generic vector IR ops, constrained FP intrinsics, target-specific compare/test intrinsics, and assembly mnemonics. Integration role is important because it validates the public zvector interface rather than raw `__builtin_s390_*` entrypoints. Risk/study note: many operations are emulated rather than direct single instructions, so this file is especially useful for understanding API-to-IR expansion patterns under strict FP.
