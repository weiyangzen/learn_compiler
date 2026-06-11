# Research: sources/llvm-project/clang/test/ClangScanDeps/_Pragma-once.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/_Pragma-once.c`
Regression test that dependency scanning honors `_Pragma("once")` outside macros. Split subfiles `a.h` and `b.h` intentionally include each other; success means scan-deps terminates like ordinary preprocessing rather than looping.
