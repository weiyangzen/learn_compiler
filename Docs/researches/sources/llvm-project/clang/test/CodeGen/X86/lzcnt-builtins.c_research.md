# Research: sources/llvm-project/clang/test/CodeGen/X86/lzcnt-builtins.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/lzcnt-builtins.c`
Purpose: checks `lzcnt` intrinsics lower to `llvm.ctlz.*` with `is_zero_undef=false`, and that constant evaluation works in C/C++ and with the experimental constant interpreter. Important symbols are `__lzcnt16`, `__lzcnt32`, `__lzcnt64`, `_lzcnt_u32`, `_lzcnt_u64`, plus `TEST_CONSTEXPR` cases from `builtin_test_helpers.h`. Dependencies are `<immintrin.h>` and helper macros only. Risk/study note: this file is about semantic equivalence and constexpr folding, not feature gating.
