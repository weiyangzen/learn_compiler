# Research: sources/llvm-project/clang/test/Index/complete-constructor-params.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/complete-constructor-params.cpp`
Purpose: constructor-call overload completion for class templates, copy constructors, and deleted copy construction through containing members (`Foo` inside `Bar`). Risk: it checks both normal constructor signatures and the absence of an invalid synthesized copy-ctor candidate under C++11, so it guards semantic filtering rather than just candidate printing.
