# Research: sources/llvm-project/clang/test/SemaCXX/warn-static-function-inheader.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-static-function-inheader.cpp`
Purpose: translation-unit side of a header test around static functions in headers and “not needed” emission warnings. It includes the header-defined `thing()` and adds another local static `another()`; integration is header hygiene plus dead-function emission when a template references these functions but is never instantiated.
