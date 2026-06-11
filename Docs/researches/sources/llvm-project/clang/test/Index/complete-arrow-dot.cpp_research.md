# Research: sources/llvm-project/clang/test/Index/complete-arrow-dot.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/complete-arrow-dot.cpp`
Purpose: tests member completion recovery for mistyped `.` vs `->`, with and without exposing fix-it annotations via `CINDEXTEST_COMPLETION_INCLUDE_FIXITS`. Study note: context classification intentionally differs (`Dot member access`, `Arrow member access`, or `Unknown`), so this file is about recovery metadata as much as the candidate list.
