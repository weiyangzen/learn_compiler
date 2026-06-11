# Research: sources/llvm-project/clang/test/ClangScanDeps/strip-visibility.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/strip-visibility.c`
Checks that visibility-related args are stripped from explicit module command lines so the same module `A` is reused across TUs compiled with different `-fvisibility` settings. The dependency graph is trivial (`A.h`), but the integration role is module cache deduplication by removing ABI-irrelevant frontend flags from module identity.
