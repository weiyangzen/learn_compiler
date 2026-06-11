# Research: sources/llvm-project/clang/test/CodeGen/asan-strings.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/asan-strings.c`
Purpose: checks how string literals are emitted under ASan on Linux vs COFF, and under `-fwritable-strings`. Important symbol is `foo` returning `"asdf"`; the checks focus on linkage (`private` vs `linkonce_odr comdat`) and constant-vs-global storage. Integration role is string-literal lowering under sanitizer instrumentation; risk is breaking COFF comdat association or misclassifying writable strings.
