# Research: sources/llvm-project/clang/test/CodeCompletion/member-access.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/member-access.c`
C member-access completion baseline plus fix-it generation for `.` vs `->` mismatches and array-to-pointer decay. The file covers direct pointer access, incorrect operator usage, cast/comma-expression bases, and array member access; it is the core C-side spec for member-access fix-it hints.
