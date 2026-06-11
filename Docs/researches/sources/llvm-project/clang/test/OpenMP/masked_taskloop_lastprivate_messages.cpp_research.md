# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_lastprivate_messages.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_lastprivate_messages.cpp`
Negative sema coverage for `lastprivate` on `masked taskloop`, including parsing errors, incomplete or const-qualified types, threadprivate/shared/static members, constructor or assignment accessibility, allocator warnings, and interactions with `firstprivate`. The class set mirrors the `firstprivate` file but stresses copy-back semantics instead of copy-in. Risk is subtle directive-version behavior, especially around whether loop vars are merely predetermined private and how const-without-mutable is diagnosed.
