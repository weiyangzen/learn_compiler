# Research: sources/llvm-project/clang/test/CodeGenCXX/reference-in-blocks.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/reference-in-blocks.cpp`
Another Blocks/C++ interop regression, this time with `__block A& tlc = *this` and a block parameter of type `range<int>&`. The file exists because earlier codegen crashed; study notes are the interaction between reference-qualified block captures, templates, and member calls through a captured reference.
