# Research: sources/llvm-project/clang/test/SemaCXX/labeled-break-continue-constexpr.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/labeled-break-continue-constexpr.cpp`
Purpose: validates named-loop `break`/`continue` in constant evaluation, including destructor execution when exiting nested loops and switches. Symbols/config: `Tracker`, constexpr functions `f1`-`f12`, array/range-for case `f10`, temporary-containing range object in `f11`. Dependencies/integration: requires `-fnamed-loops`; runs under both constant evaluators. Risks/study: the destructor-tracking cases are the most interesting because they show constant evaluation must preserve normal unwinding/lifetime behavior for labeled exits.
