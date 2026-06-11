# Research: sources/llvm-project/clang/test/ClangScanDeps/more-content-after-headerguard.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/more-content-after-headerguard.c`
Regression for the preprocessor’s header-guard optimization in the scanner: `top.h` has tokens after the closing `#endif`, so a second include must not be suppressed. Dependencies `n1.h`, `n2.h`, and conditional `n3.h` prove the scanner respects “extra content after guard” and reprocesses the header.
