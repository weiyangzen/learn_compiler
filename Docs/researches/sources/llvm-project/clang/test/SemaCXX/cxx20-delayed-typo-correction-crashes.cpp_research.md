# Research: sources/llvm-project/clang/test/SemaCXX/cxx20-delayed-typo-correction-crashes.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx20-delayed-typo-correction-crashes.cpp`
Purpose: crash-regression test for delayed typo correction in the presence of coroutines and lambdas. Important symbols are `f2`, missing `task`, undeclared `v1`/`v2`, and the include of `std-coroutine.h`. Integration role is robustness of diagnostic recovery; the exact errors matter less than “do not crash while issuing them.”
