# Research: sources/llvm-project/clang/test/CodeGenCXX/default-destructor-nested.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/default-destructor-nested.cpp`
Purpose: crash-only coverage for a nested private class with an implicitly generated destructor chain. Important symbols are `A`, `B::C`, and `B::C::C()`. There are no FileCheck assertions; success is “emit LLVM only without crashing.”
