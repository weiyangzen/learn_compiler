# Research: sources/llvm-project/clang/test/SemaCXX/storage-class.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/storage-class.cpp`
Purpose: checks C++ warnings around `extern` variables with initializers and illegal storage classes on type declarations. Important symbols: `PR6495a/b/c`, `extern struct Test1 {};`, and `extern "C" struct Test0 {}`. Dependencies/integration: parser/Sema plus warning emission; distinguishes variable declarations from type declarations and treats language-linkage contexts specially. Risks/study notes: small file but clarifies that `extern "C"` on a struct declaration is not the same as `extern` storage-class misuse.
