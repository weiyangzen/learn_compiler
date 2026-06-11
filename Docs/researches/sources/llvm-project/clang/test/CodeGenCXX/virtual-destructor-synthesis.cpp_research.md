# Research: sources/llvm-project/clang/test/CodeGenCXX/virtual-destructor-synthesis.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-destructor-synthesis.cpp`
Purpose: ensure building `pile_box(box*)` triggers synthesized virtual destructor support, notably an `operator delete` reference for base `box`. This is a compact regression for implicit virtual dtor machinery.
