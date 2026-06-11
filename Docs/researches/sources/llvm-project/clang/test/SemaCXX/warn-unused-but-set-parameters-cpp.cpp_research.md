# Research: sources/llvm-project/clang/test/SemaCXX/warn-unused-but-set-parameters-cpp.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-but-set-parameters-cpp.cpp`
C++-specific `-Wunused-but-set-parameter` coverage for ordinary functions and blocks, with exemptions for struct-value parameters and references to match GCC behavior. The `unused` attribute on `z` confirms explicit suppression still works.
