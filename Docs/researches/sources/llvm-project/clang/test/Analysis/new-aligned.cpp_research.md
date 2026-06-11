# Research: sources/llvm-project/clang/test/Analysis/new-aligned.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/new-aligned.cpp`
Purpose: simple C++17 smoke test for implicit aligned allocation syntax. Important symbol is `alignas(1024) S`; integration role is ensuring the core analyzer accepts aligned `new`/`delete` without spurious diagnostics.
