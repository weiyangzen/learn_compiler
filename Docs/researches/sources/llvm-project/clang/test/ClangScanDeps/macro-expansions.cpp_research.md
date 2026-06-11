# Research: sources/llvm-project/clang/test/ClangScanDeps/macro-expansions.cpp

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/macro-expansions.cpp`
Regression that dependency scanning handles ordinary macro expansion and built-in feature macros without losing includes. `FN_MACRO(a)` guards `header1.h` and `__has_cpp_attribute(clang::fallthrough)` guards `header2.h`; both should appear in deps.
