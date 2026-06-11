# Research: sources/llvm-project/clang/test/CodeGen/target-features-error-2.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/target-features-error-2.c`
Purpose: negative tests for missing x86 target features and feature-sensitive inlining. Each `NEED_*` block exercises a specific builtin requirement (`avx`, `avx512f`, `movdiri`) or an `always_inline` helper with a superset target string (`clwb`). Risk is incomplete feature dependency checking or incorrect inlining diagnostics.
