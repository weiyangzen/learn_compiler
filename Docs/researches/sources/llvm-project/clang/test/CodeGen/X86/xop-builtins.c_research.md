# Research: sources/llvm-project/clang/test/CodeGen/X86/xop-builtins.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/xop-builtins.c`
Purpose: Large XOP intrinsic lowering and constexpr suite covering multiply-accumulate, horizontal add/sub, conditional move, permutations, rotates/shifts, compare wrappers, and fractional extract ops. Important symbols/config: many `test_mm_*`/`test_mm256_*` functions; `TEST_CONSTEXPR` validates several compositional intrinsics like `_mm_cmov_si128`, rotate immediates, and variable rotates. Dependencies/integration: `<x86intrin.h>` and `builtin_test_helpers.h`; checks both direct `llvm.x86.xop.*` intrinsics and generic IR patterns like `llvm.fshl` or `and/or/xor`. Risks/study notes: strong breadth, but not full parameter-space coverage; comments tie some behavior to LLVM fast-isel tests, making this useful as front-end counterpart.
