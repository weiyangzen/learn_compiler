# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_private_messages.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_private_messages.cpp`
Sema coverage for `private` on `masked taskloop`, including malformed lists, incomplete types, threadprivate rejection, class-member forms like `private(this->a)`, templated member access, and allocator warnings. The nested class examples `S4`-`S7` are the interesting part because they probe current-class member acceptance versus external-object member rejection. Integration-wise this targets OpenMP data-sharing plus C++ member-expression parsing; a study point is how `private` differs from `firstprivate`/`lastprivate` by not requiring copy constructors.
