# Research: sources/llvm-project/clang/test/CodeGenCXX/destructor-calls.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/destructor-calls.cpp`
Purpose: runtime-oriented source exercising destructor call ordering across inheritance and members. Important symbols are `B/M/P/N/O`, static `val`, and `main`; there are no FileCheck lines, so this is just an emit-only source ensuring complex destructor chains compile. Study note: the printed side effects document expected execution order even though the test does not assert IR.
