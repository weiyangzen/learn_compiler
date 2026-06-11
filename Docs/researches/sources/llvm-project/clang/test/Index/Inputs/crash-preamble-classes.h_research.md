# Research: sources/llvm-project/clang/test/Index/Inputs/crash-preamble-classes.h

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/Inputs/crash-preamble-classes.h`
C++ header with incomplete base `Incomplete`, derived `X`, and `Y` inheriting constructors via `using X::X;`. It is a crash-oriented preamble fixture stressing incomplete-type inheritance and constructor inheritance during indexing.
