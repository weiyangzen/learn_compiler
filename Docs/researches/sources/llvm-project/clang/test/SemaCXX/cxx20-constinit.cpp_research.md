# Research: sources/llvm-project/clang/test/SemaCXX/cxx20-constinit.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx20-constinit.cpp`
Purpose: one-line positive test that `constinit` can apply to a weak global. Important symbol is `constinit int a __attribute__((weak)) = 0;`. Integration role is a syntax/semantic smoke test for storage attributes plus `constinit`.
