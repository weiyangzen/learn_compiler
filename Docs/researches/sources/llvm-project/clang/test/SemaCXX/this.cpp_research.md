# Research: sources/llvm-project/clang/test/SemaCXX/this.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/this.cpp`
Purpose: baseline error test that `this` cannot appear outside non-static member functions. Important symbols: global `int x = this;` and identical use in free `f()`. Dependencies/integration: parser/Sema only. Risks/study notes: minimal sentinel.
