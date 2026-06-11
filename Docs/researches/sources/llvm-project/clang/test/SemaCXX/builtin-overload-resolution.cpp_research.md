# Research: sources/llvm-project/clang/test/SemaCXX/builtin-overload-resolution.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/builtin-overload-resolution.cpp`
Purpose: regression for `__builtin_addressof` and ODR-use bookkeeping. Important symbols: local `static constexpr int Value` inside `test_odr_used`. Dependencies/config: emits an object file. Integration role: prevents a past crash involving `MaybeODRUseExprs`. Risks/study notes: minimal semantic surface; mostly a non-crash regression.
