# Research: sources/llvm-project/clang/test/ClangScanDeps/skipping-unmatched-if.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/skipping-unmatched-if.c`
Negative preprocessing regression: skipping a disabled branch (`#if 0`) must still diagnose an unterminated conditional in `header1.h`. `header2.h` is intentionally normal to show the scanner stops on the real structural error rather than continuing with corrupted directive state.
