# Research: sources/llvm-project/clang/test/SemaCXX/warn-unused-comparison.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-comparison.cpp`
Exercises `-Wunused-comparison` on builtin and overloaded `==`, `!=`, and relational operators across statements, control-flow bodies, macros, statement expressions, and self-comparison. Important integration details are the note text suggesting `=` or `|=` and the distinction between overloaded operators returning references vs booleans.
