# Research: sources/llvm-project/clang/test/SemaCXX/warn-variable-not-needed.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-variable-not-needed.cpp`
Tests the stronger “variable is not needed and will not be emitted” warning for internal-linkage globals/templates, plus a static data member that is only incremented in a method and therefore becomes “set but not used”. Integration role is dead-emission analysis rather than plain unused-variable checking.
