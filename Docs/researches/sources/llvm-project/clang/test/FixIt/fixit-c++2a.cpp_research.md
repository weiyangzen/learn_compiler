# Research: sources/llvm-project/clang/test/FixIt/fixit-c++2a.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-c++2a.cpp`
C++20 fix-it coverage for pack init-capture syntax and several `constinit` mismatch scenarios, including macro-mediated spellings like `ABSL_CONST_INIT` and `MY_CONST_INIT`. It verifies both removal of illegal constrained pack syntax forms and insertion/removal of the right spelling for `constinit`-equivalent annotations. Study note: the macro cases are particularly important because the preferred fix is not always the literal keyword.
