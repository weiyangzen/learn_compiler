# Research: sources/llvm-project/clang/test/CodeGen/alloc-token-lower.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/alloc-token-lower.c`
Purpose: tests alloc-token lowering across optimization levels and ABI modes, including no-sanitize escape hatches, standard libcalls, non-libcall malloc-attributed functions, and `malloc_span` returns. Important symbols/config: `test_malloc`, `no_sanitize_malloc`, `nonstandard_malloc`, `__size_returning_new`, flags `-fsanitize-alloc-token-fast-abi`, and metadata `!alloc_token`; integration is frontend+lowering pass coordination for sanitizer-generated wrapper names and attributes. Risks/study notes: default vs fast-ABI naming and the policy distinction between standard allocators and arbitrary malloc-attributed functions are both deliberate.
