# Research: sources/llvm-project/clang/test/CodeGen/X86/x86-bswap.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86-bswap.c`
Purpose: Verify byte-swap builtins lower to generic LLVM `bswap` intrinsics and fold in constexpr evaluation. Important symbols/config: `test__bswapd`, `test_bswap`, `test__bswapq`, `test_bswap64` with `TEST_CONSTEXPR` examples; runs in C/C++ and old/new constant interpreters. Dependencies/integration: `<x86intrin.h>` plus `builtin_test_helpers.h`; checks `llvm.bswap.i32/i64`. Risks/study notes: simple smoke test, but useful because it covers both frontend builtin aliases and compile-time evaluation.
