# Research: sources/llvm-project/clang/test/CodeGen/X86/x86_64-arguments-darwin.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-arguments-darwin.c`
Purpose: Regression for passing a struct with anonymous union containing `long double` on x86_64 Darwin. Important symbols/config: `str`, `func`, global `ss`, `f9122143`. Dependencies/integration: single check that `func` declaration uses `(i64, double)`, reflecting Darwin ABI classification of this aggregate. Risks/study notes: tiny but very ABI-specific.
