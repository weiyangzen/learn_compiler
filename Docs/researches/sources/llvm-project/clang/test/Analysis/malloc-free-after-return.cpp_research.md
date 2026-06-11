# Research: sources/llvm-project/clang/test/Analysis/malloc-free-after-return.cpp

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/malloc-free-after-return.cpp`
- Purpose: verifies `cplusplus.NewDelete` catches returning a pointer to storage freed by a temporary or local destructor.
- Key configuration: `cplusplus.NewDelete`.
- Important symbols: `struct S` owning `Data`, `getData()`, `freeAfterReturnTemp`, `freeAfterReturnLocal`.
- Dependencies: simulated C++ headers only.
- Integration role: exercises lifetime/destructor ordering when returning raw pointers extracted from RAII objects.
- Risks/study notes: both cases are use-after-release-at-return, not later dereference; the checker must diagnose escaping dead ownership.
