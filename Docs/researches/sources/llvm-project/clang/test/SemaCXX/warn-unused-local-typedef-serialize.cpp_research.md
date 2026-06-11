# Research: sources/llvm-project/clang/test/SemaCXX/warn-unused-local-typedef-serialize.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-local-typedef-serialize.cpp`
PCH serialization regression for `-Wunused-local-typedef`. The typedef inside `myfun()` should warn when the PCH is consumed, not while the header PCH is built, and the warning should repeat on each use.
