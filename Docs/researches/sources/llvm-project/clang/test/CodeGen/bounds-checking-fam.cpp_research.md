# Research: sources/llvm-project/clang/test/CodeGen/bounds-checking-fam.cpp

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bounds-checking-fam.cpp`
Purpose: C++ regression that disables bounds checks on a trailing `[1]` member in a derived class even though the class lacks standard layout. `S : C` with `tail[1]` and `test_one` enforce the permissive `STRICT-0` behavior. Integration role: keeps C++ FAM heuristics aligned with existing extension expectations. Risk/study note: this intentionally accepts a non-standard-layout class as FAM-like.
