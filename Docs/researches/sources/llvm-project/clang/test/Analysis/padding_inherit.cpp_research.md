# Research: sources/llvm-project/clang/test/Analysis/padding_inherit.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/padding_inherit.cpp`
Purpose: focused inheritance regression for padding diagnostics when a derived class has no fields and inherits padding-heavy layout from a base. Important symbols are `FakeIntSandwich`, `AnotherIntSandwich`, and the global `ais[100]`; integration role is array-amplified padding reporting through inheritance. Risk/study note: multiple inheritance is explicitly unsupported here.
