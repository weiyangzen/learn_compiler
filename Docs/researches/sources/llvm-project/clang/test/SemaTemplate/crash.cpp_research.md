# Research: sources/llvm-project/clang/test/SemaTemplate/crash.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/crash.cpp`
Purpose: minimal negative test for invalid out-of-line member definitions of an undeclared class template specialization.

- Configuration: `not %clang_cc1 -verify %s -std=c++11`.
- Important symbols: `S<T>::mem1`, `S<T>::mem2`.
- Dependencies: parser + semantic lookup for out-of-line definitions.
- Integration role: ensures missing primary template/class declaration is diagnosed rather than crashing during template member definition processing.
- Risks: intentionally incomplete source; mostly a recovery path check.
- Study notes: `mem2` includes a body so both declaration-only and definition paths are exercised.
