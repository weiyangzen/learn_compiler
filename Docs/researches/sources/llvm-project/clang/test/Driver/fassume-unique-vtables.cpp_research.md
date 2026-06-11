# Research: sources/llvm-project/clang/test/Driver/fassume-unique-vtables.cpp

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/fassume-unique-vtables.cpp`
Purpose: checks `-fno-assume-unique-vtables` forwarding and that later `-fassume-unique-vtables` cancels it. Role: last-option-wins plumbing for C++ devirtualization semantics. Risk: flag inversion handling.
