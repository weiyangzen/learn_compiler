# Research: sources/llvm-project/clang/test/SemaCXX/warn-static-outside-class-definition.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-static-outside-class-definition.cpp`
Purpose: MS-compatibility test for rejecting or warning on `static` in out-of-class member definitions. Important config is `_MSC_VER`-dependent severity and `-fms-compatibility-version=12.0`; integration is parser/Sema compatibility behavior for Microsoft dialects.
