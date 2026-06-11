# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_shared_messages.cpp

Source group: `group-005899-6ae3b5b1710e`
Grouped report: `Docs/researches/groups/group-005899-6ae3b5b1710e_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_shared_messages.cpp`
- **Purpose:** Diagnostic coverage for the `shared(...)` clause on `#pragma omp parallel master`.
- **Important symbols/configuration:** Simple `-verify` runs for OpenMP and simd; test data includes incomplete type `S1`, const globals/arrays, `S4`/`S5` objects, reference `j`, and threadprivate variables `h` and `B::x`.
- **What it validates:** Syntax failures, non-variable expressions, type-name misuse, acceptance of normal shareable variables, rejection of threadprivate/thread-local items, and conflicts with `private`/`firstprivate`.
- **Dependencies:** OpenMP clause parsing plus variable attribute tracking across nested `parallel master` regions.
- **Integration role:** Ensures `shared` clause semantics remain correct for the `parallel master` composite directive, including nested scoping cases where `j` references an outer variable.
- **Risks / study notes:** Small file but subtle in nested-region behavior; good reference for data-sharing attribute conflicts rather than codegen.
