# Research: sources/llvm-project/clang/test/SemaCXX/complex-conversion.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/complex-conversion.cpp`
Purpose: enforces C++’s ban on implicit `_Complex` to real conversion. Important symbols: `func`, `take`, `_Complex float` / `_Complex double`, `B`. Dependencies/config: verify test using GNU complex extension syntax. Integration role: checks assignment, parameter passing, and explicit-cast escape hatches, while noting that conversion to `bool` is special. Risks/study notes: depends on Clang’s C99 complex extension behavior inside C++.
