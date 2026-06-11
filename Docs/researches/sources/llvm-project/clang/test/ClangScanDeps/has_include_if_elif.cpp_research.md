# Research: sources/llvm-project/clang/test/ClangScanDeps/has_include_if_elif.cpp

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/has_include_if_elif.cpp`
Preprocessor test covering `__has_include` in both `#if` and `#elif`, directly and via macros. The expected dependency list includes all four headers, so the study point is that scan-deps must evaluate these forms conservatively enough to capture real header references.
