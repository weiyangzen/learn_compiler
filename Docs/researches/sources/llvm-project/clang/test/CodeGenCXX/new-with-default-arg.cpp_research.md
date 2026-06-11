# Research: sources/llvm-project/clang/test/CodeGenCXX/new-with-default-arg.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/new-with-default-arg.cpp`
Purpose: compile-only test for class-specific `operator new` overloads with default arguments and placement syntax. Key symbols are classes `A`, `B`, `C` and functions `x/y/z`. Dependencies/integration: overload resolution and argument completion for `new` expressions. Risks/study notes: no FileCheck; mainly guards against frontend mishandling default args in allocator calls.
