# Research: sources/llvm-project/clang/test/Analysis/new-ctor-recursive.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/new-ctor-recursive.cpp`
Purpose: stress test for recursive/custom placement `operator new`, constructor chaining, global escape, and leak tracking with `cplusplus.NewDeleteLeaks`. Important symbols are `ConstructionKind`, overloaded `operator new(size_t, S*)`, recursive `new (nullptr) S(5)`, and `global_s`; integration role is complex allocation-expression sequencing. Risks/study notes: the in-file comments outline the intended execution order and are the main study aid for understanding analyzer state transitions.
