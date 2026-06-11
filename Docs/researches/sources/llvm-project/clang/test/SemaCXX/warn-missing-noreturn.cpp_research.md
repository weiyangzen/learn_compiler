# Research: sources/llvm-project/clang/test/SemaCXX/warn-missing-noreturn.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-missing-noreturn.cpp`
Purpose: tests `-Wmissing-noreturn` in templates, constructors, loops, destructors, and indirect/template calls. Important cases are constructor `A(int)` initialized from a noreturn function, virtuals that should not warn, and CFG-with-destructors regressions; integration is control-flow analysis plus attribute inference, with risk around template-dependent callees (`thingy`) and destructor edges.
