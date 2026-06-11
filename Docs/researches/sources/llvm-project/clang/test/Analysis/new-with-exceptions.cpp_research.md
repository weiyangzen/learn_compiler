# Research: sources/llvm-project/clang/test/Analysis/new-with-exceptions.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/new-with-exceptions.cpp`
Purpose: explores how exception specifications on `operator new` affect assumed non-nullness for scalar and array new, including placement-like overloads. Important symbols are `NoThrow`, `NoExcept`, `DefaultThrow`, `ExplicitThrow`, and `operator new[](size_t, int) noexcept`; integration role is differentiating throwing vs non-throwing allocation assumptions. Study note: scalar `new` on no-throw types remains `UNKNOWN`, while array `new` is modeled more optimistically here.
