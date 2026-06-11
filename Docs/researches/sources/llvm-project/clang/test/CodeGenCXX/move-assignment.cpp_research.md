# Research: sources/llvm-project/clang/test/CodeGenCXX/move-assignment.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/move-assignment.cpp`
Purpose: checks synthesized move assignment for aggregate-like `B` calls `A::operator=(A&&)` for the class member and bulk-copies the trailing trivial fields. Key symbols are `A`, `B`, and `test1()`. Dependencies/integration: C++11 special member generation and LLVM memcpy emission. Risks/study notes: test specifically guards against scalar stores replacing the expected memcpy chunk.
