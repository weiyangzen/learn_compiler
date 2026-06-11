# Research: sources/llvm-project/clang/test/AST/pragma-multiple-attributes-declspec.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/AST/pragma-multiple-attributes-declspec.cpp`
Windows/MS-compatibility regression for applying multiple `__declspec` attributes via `#pragma clang attribute`. It checks that `func1` gets both `DLLExportAttr` and `NoInlineAttr` under `-fms-extensions -fms-compatibility`; this is a narrow pragma plumbing test for declspec lists.
