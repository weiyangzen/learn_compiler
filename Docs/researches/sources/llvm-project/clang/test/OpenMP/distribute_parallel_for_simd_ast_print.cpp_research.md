# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_ast_print.cpp

Source group: `group-005857-5678e4698818`
Grouped report: `Docs/researches/groups/group-005857-5678e4698818_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_ast_print.cpp`
- Purpose: AST-printer regression for `#pragma omp distribute parallel for simd` across OpenMP 4.5, 5.0, 5.1, and 6.0, including PCH replay.
- Important symbols/configuration: `struct S`; template base `S7<T>`; derived `S8`; template `tmain<T, N>`; static/threadprivate vars `a` and `g`; `main`’s `x[200]`; version switches `OMP5` and `OMP51`. `RUN:` lines combine `-ast-print`, `-emit-pch/include-pch`, `-verify`, multiple `-fopenmp-version` values, and FileCheck prefixes `CHECK`, `OMP45`, `OMP50`, `OMP51`.
- Dependencies: Clang AST printing and OpenMP clause pretty-printing, including version-gated syntax selection.
- Integration role: Ensures printed pragmas preserve semantic normalization and version-specific spelling. Key examples are member qualification rewrites (`a` to `this->a`, `S7<S>::a` to `this->S7<S>::a`), clause list formatting, `linear(i: step(2))`, and `order(concurrent)` versus `order(unconstrained: concurrent)`.
- Risks: Extremely formatting-sensitive. Small pretty-printer or clause-ordering changes can break many checks, and each version/PCH combination multiplies the failure surface.
- Study notes: The test is mostly about normalized output, not execution. `dist_schedule` and `schedule` are both exercised, along with `default`, `copyin`, `firstprivate`, `lastprivate`, `allocate`, `collapse`, `reduction`, `aligned`, `linear`, `safelen`, `simdlen`, `if(simd: ...)`, `nontemporal`, and `order(...)`. The nested-loop examples verify that the printer emits the original collapsed loop structure after the pragma.
