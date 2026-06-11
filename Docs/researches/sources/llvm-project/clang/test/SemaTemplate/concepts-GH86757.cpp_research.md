# Research: sources/llvm-project/clang/test/SemaTemplate/concepts-GH86757.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/concepts-GH86757.cpp`
Crash/fatal-error regression involving concepts after an unrecoverable parse error. After `undefined;` triggers the fatal diagnostic, later concept and constrained-class syntax should not crash the compiler even though the source is incomplete (`template <g> struct h` missing a semicolon/body transition). Integration role is robust recovery in concepts parsing.
