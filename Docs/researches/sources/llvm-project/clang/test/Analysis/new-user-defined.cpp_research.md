# Research: sources/llvm-project/clang/test/Analysis/new-user-defined.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/new-user-defined.cpp`
Purpose: checks initialization semantics for a class-specific `operator new` that forwards to global `::operator new`. Important symbols are aggregate/value initialization forms `new S`, `new S{}`, `new S{1}` and `escape`; integration role is proving that custom allocation does not suppress ordinary initialization reasoning. Risk/study note: the first case is marked `FIXME`: uninitialized-field use is only `UNKNOWN`, not a stronger undefined-value warning.
