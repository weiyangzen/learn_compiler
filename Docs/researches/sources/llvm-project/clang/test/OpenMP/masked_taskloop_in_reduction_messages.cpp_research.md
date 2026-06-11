# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_in_reduction_messages.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_in_reduction_messages.cpp`
Large sema matrix for `in_reduction` on `masked taskloop`, versioned across OpenMP 5.1, 5.2, and 6.0. Important pieces are `taskgroup task_reduction(...)` pairing, user-defined reduction `red`, deprecated `-` handling, type/operator validity checks, const/threadprivate/shared restrictions, same-object requirements across threads, and allocator warnings. Its integration role is version-sensitive reduction semantics; study note is that this file is a dense map of reduction rules and exact evolution between spec versions.
