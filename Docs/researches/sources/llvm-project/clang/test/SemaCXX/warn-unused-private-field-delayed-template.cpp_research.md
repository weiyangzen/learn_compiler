# Research: sources/llvm-project/clang/test/SemaCXX/warn-unused-private-field-delayed-template.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-private-field-delayed-template.cpp`
Regression for `-Wunused-private-field` under delayed template parsing. The template method writes `x`, so no warning should appear even when the parse is deferred; this is Windows/MSVC-compat plumbing.
