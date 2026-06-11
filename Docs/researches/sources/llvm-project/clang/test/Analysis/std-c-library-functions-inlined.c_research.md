# Research: sources/llvm-project/clang/test/Analysis/std-c-library-functions-inlined.c

Source group: `group-005046-e97b1e3cfdb4`
Grouped report: `Docs/researches/groups/group-005046-e97b1e3cfdb4_research.md`

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-inlined.c`
Purpose: crash-only test when a standard function name is redefined in user code and callable through a function pointer. Important symbols are local `isdigit` definition and loop on `func(x)`. Integration role is preventing summary/inlining confusion with user implementations.
