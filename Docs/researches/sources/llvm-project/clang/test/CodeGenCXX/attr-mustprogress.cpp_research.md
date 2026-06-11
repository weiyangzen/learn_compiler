# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-mustprogress.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-mustprogress.cpp`
- Purpose: locks down when Clang emits `llvm.loop.mustprogress` metadata for loops under different C++ standards and `-ffinite-loops`/`-fno-finite-loops`.
- Important symbols/config: infinite obvious loops (`for(;;)`, `while(1)`, `do...while(1)`) should not get mustprogress; conditionally terminating loops like `while (a == b)` should in C++11+ and with `-ffinite-loops`. `compound1` shows a non-empty infinite loop body still should not gain mustprogress.
- Dependencies/integration: combines language-mode semantics with driver flags and loop metadata generation.
- Risks: semantics are subtle and standard-driven; misread comments could cause false expectations. This is a good map of Clang’s finite-loop policy rather than a general LLVM loop test.
