# Research: sources/llvm-project/clang/test/SemaCXX/warn-unused-label-error.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-label-error.cpp`
Regression for unused-label warnings interacting with misplaced attributes and pragmas. It shows that correct label warnings still appear (`A`, `B`) but secondary unused-label noise is suppressed when parse errors intervene (`C`, `D` cases).
