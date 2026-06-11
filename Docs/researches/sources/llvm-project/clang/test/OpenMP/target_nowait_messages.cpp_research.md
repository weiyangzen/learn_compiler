# Research: sources/llvm-project/clang/test/OpenMP/target_nowait_messages.cpp

Source group: `group-005929-82f23b7ed465`
Grouped report: `Docs/researches/groups/group-005929-82f23b7ed465_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_nowait_messages.cpp`
Purpose: versioned diagnostics test for `nowait` on `target`, especially the OpenMP 6.0 grammar change from bare modifier to expression-bearing clause.

- Key setup: runs under OpenMP 4.5, 5.1, 5.2, and 6.0, plus `-fopenmp-simd`; separate verify prefixes distinguish `omp-52-and-earlier` from `omp-60-and-later`.
- Important symbols: trivial `foo()`, `main`, local `argc/argv/i`.
- Coverage: malformed `nowait(`, `nowait(argc))`, mixed `nowait` with `device`, arithmetic/assignment/ternary expressions, and undeclared identifier `S1`.
- Core expectation: pre-6.0 mostly treats `nowait (...)` as extra ignored tokens with warnings; 6.0 parses it as a clause requiring a valid expression and emits parse/semantic errors instead.
- Dependencies: OpenMP version gating in parser/sema, warning-vs-error policy, clause grammar handling.
- Integration role: regression guard for standards-version-conditioned parsing of `target nowait`.
- Risks/study notes: useful when touching clause parsing tables or updating supported OpenMP revision behavior, because it captures both permissive legacy parsing and stricter new syntax.
