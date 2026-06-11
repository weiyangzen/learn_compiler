# Research: sources/llvm-project/clang/test/SemaCXX/override-in-system-header.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/override-in-system-header.cpp`
Ensures override-related macros originating in a system header do not cause stray diagnostics. The visible code just declares matching virtual methods and COM-style macros. Integration is system-header location handling.
