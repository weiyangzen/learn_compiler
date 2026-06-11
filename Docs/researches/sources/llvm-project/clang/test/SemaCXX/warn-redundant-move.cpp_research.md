# Research: sources/llvm-project/clang/test/SemaCXX/warn-redundant-move.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-redundant-move.cpp`
Purpose: tests `-Wredundant-move` when an explicit `std::move` is unnecessary because implicit move already applies. The strongest case is `test5(D d)`, backed by `-ast-dump` checks to prove an implicit move exists; integration is return-statement move analysis, with template sections showing warnings only when type dependence does not block certainty.
