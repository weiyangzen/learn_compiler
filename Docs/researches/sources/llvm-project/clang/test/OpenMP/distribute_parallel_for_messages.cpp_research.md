# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_messages.cpp

Source group: `group-005855-cb50b0b12780`
Grouped report: `Docs/researches/groups/group-005855-cb50b0b12780_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_messages.cpp`
- Purpose: general diagnostic coverage for `#pragma omp distribute parallel for`, especially clause legality, OpenMP version-specific `order(...)` behavior, structured-block/control-flow restrictions, and duplicate clause rejection.
- Important symbols/configuration: `RUN:` lines split expectations by `omp45`, `omp50`, and `omp51`, plus `-fopenmp-simd`. `xxx()` checks normal C/C++ diagnostics still fire inside the construct (`-Wuninitialized`). `main()` and helper functions cover extra tokens after pragmas, illegal clauses like `linear`, duplicate `collapse`, `default(none)` data-sharing enforcement, illegal `goto`/`break`/`return`, and misplaced attributes.
- Dependencies: Clang `-verify` harness with multiple verify prefixes, OpenMP parser/Sema, and combined `target` + `teams` context for most positive/negative cases.
- Integration role: acts as a front-end regression suite for directive parsing and region semantics, ensuring version-gated clause handling (`order(concurrent)` only from newer specs), correct structured-block enforcement, and rejection of disallowed control flow across OpenMP regions.
- Risks: expected diagnostics vary by OpenMP version, so parser or spec-support changes can require synchronized updates across three verify modes. The test also depends on exact structured-block rules, which are easy to regress when refactoring parser recovery.
- Study notes: read the `order(...)` cases first to see spec evolution across 4.5/5.0/5.1, then the control-flow cases (`goto`, `break`, `return`), then the clause legality checks (`linear`, duplicate `collapse`, `default(none)`). `test_cancel()` has no expected diagnostic, so it serves as an acceptance case for `cancel for` nested under this construct.
