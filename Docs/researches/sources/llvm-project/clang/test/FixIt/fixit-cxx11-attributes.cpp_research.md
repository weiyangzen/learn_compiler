# Research: sources/llvm-project/clang/test/FixIt/fixit-cxx11-attributes.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-cxx11-attributes.cpp`
Purpose: regression for C++11 attribute-placement fix-its. Symbols/config: `ClassSpecifier`, `BaseSpecifier`, `_Clang` scope suggestion, `// RUN:` with `-fixit` and parseable fixits. Deps/integration: `clang_cc1`, `FileCheck`, warning/error verifier. Risks/study: validates insertion/removal ranges around class/base-specifier grammar where duplicated fix-it anchors are easy to regress.
