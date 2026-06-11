# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_firstprivate_messages.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_firstprivate_messages.cpp`
Extensive sema test for `firstprivate` on `masked taskloop`, spanning incomplete types, arrays, references, threadprivate variables, copy-constructor accessibility, interaction with `parallel` data-sharing, reduction conflicts, allocator warnings, and predetermined loop-variable privacy. The custom classes `S1`-`S6`, globals `h`, `B::x`, and templated `foomain` are the important scaffolding. It integrates with OpenMP data-sharing analysis and C++ copy semantics; biggest risk is duplicated coverage with related directives, but that duplication is deliberate to pin directive-specific messages.
