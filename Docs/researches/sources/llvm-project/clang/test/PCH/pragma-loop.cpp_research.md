# Research: sources/llvm-project/clang/test/PCH/pragma-loop.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pragma-loop.cpp`
Purpose: AST-print round-trip test for loop pragmas through PCH. It covers `#pragma clang loop` variants, `#pragma unroll`, `#pragma nounroll`, template-dependent pragma arguments, and OpenMP `loop bind(...)` forms inside methods `run1`–`run10`. Risk is pragma annotation loss or canonicalization changes during serialization.
