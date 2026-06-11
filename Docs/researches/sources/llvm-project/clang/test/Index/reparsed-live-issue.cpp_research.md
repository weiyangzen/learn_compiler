# Research: sources/llvm-project/clang/test/Index/reparsed-live-issue.cpp

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/reparsed-live-issue.cpp`
Purpose: regression test for a live reparse diagnostic. Local code only includes `Inputs/reparse-issue.h`; `RUN` reparses with two remap variants and expects a specific error at `reparse-issue.h:4:1` about a missing type specifier. Dependency is the unavailable remapped header pair; study note: the value here is diagnostic stability across reparses, not AST content.
