# Research: sources/llvm-project/clang/test/SemaCXX/trivial-destructor.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/trivial-destructor.cpp`
Purpose: counterpart for `__has_trivial_destructor`. Important symbols: `T1`..`T8`; notably `T3/T4` demonstrate that virtual functions / virtual bases do not by themselves make the destructor nontrivial in these cases. Dependencies/integration: compile-time builtin checks. Risks/study notes: useful contrast with constructor triviality.
