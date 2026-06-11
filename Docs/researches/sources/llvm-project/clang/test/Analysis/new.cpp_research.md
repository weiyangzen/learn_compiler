# Research: sources/llvm-project/clang/test/Analysis/new.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/new.cpp`
Purpose: large end-to-end suite for C++ new/delete, placement new, custom new, initialization, invalidation, destructor execution, and interaction with `unix.Malloc`. Important symbols include implicit global `::operator new`, custom placement forms, `SomeClass::f`, `PtrWrapper`, destructor side-effect classes, `NoReturnDtor`, aggregate new, and array delete. Risks/study notes: the file mixes correct behavior, modeled-but-imperfect behavior (`FIXME` on array delete warnings, placement-new no-init), and cross-checker interactions like use-after-free via `operator delete` or placement new on freed storage.
