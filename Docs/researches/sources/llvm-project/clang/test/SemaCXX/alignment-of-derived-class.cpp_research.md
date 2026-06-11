# Research: sources/llvm-project/clang/test/SemaCXX/alignment-of-derived-class.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/alignment-of-derived-class.cpp`
Purpose: validates how alignment from an empty aligned base propagates to derived classes, with a special `__SCE__` platform split. `A` is aligned(16), and `B1`..`B6` vary explicit derived alignment requests. Integration role is target-conditional class layout semantics; risk is platform hooks accidentally changing derived alignment inheritance.
