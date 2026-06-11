# Research: sources/llvm-project/clang/test/Analysis/test-separate-retaincount.cpp

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/test-separate-retaincount.cpp`
Purpose: verifies that disabling one OS X retain-count checker does not disable the other. Separate RUN lines turn off `osx.cocoa.RetainCount` or `osx.OSObjectRetainCount` and expect the corresponding overrelease warning on `CFTypeRef` or `OSObject`. Integration role: tests checker modularity and namespace separation in the `osx` package. Risk is cross-checker coupling where one disable mask suppresses unrelated diagnostics.
