# Research: sources/llvm-project/clang/test/SemaCXX/explicitly-defaulted.cpp

Source group: `group-006072-c8e5acb67a61`
Grouped report: `Docs/researches/groups/group-006072-c8e5acb67a61_research.md`

## `sources/llvm-project/clang/test/SemaCXX/explicitly-defaulted.cpp`
- Purpose: checks that explicitly defaulted special members become implicitly deleted when bases or members have deleted corresponding operations, and that diagnostics suggest `delete`.
- Important configuration: `-std=c++11 -verify`.
- Important symbols: `Deleted`, `Derive`, `Member`, template `TDerive<T>`, alias `ShouldDelete`.
- Dependencies/integration: depends on special-member generation, deleted-function propagation from bases/members, warning emission for explicitly-defaulted-but-deleted functions, and template instantiation notes.
- Risks: fix-it/note behavior is part of the contract here; changes in special-member reasoning or note wording can break expectations.
- Study notes: `Derive` and `Member` mirror each other for base-driven vs field-driven deletion.
