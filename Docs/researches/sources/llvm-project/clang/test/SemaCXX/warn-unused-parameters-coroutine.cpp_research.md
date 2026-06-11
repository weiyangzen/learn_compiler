# Research: sources/llvm-project/clang/test/SemaCXX/warn-unused-parameters-coroutine.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-parameters-coroutine.cpp`
Coroutine-specific check that normal unused-parameter analysis still fires on coroutine-returning functions and coroutine lambdas. It depends on `Inputs/std-coroutine.h` but the interesting behavior is only diagnostic preservation through coroutine transformation.
