# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_lastprivate_messages.cpp

Source group: `group-005995-10f55ed527c9`
Grouped report: `Docs/researches/groups/group-005995-10f55ed527c9_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_lastprivate_messages.cpp`
- Purpose: semantic/diagnostic coverage for `lastprivate` on `teams distribute parallel for`, verifying parser errors, type restrictions, data-sharing conflicts, and copy/assignment requirements.
- Configuration: `RUN:` lines test both OpenMP 4.5 and default newer mode (`omp51` labels), under `-fopenmp` and `-fopenmp-simd`, using `-verify` comments as the oracle.
- Important symbols: forward-declared `S1`, classes `S2`..`S6`, threadprivate variable `h`, namespace-threadprivate alias `B::x`, template `foomain<I,C>`, and main-scope variables such as const objects/arrays and references. These are crafted to trigger specific diagnostics: incomplete type, const qualification, private constructors, private assignment, predetermined shared/static state, and reference/private conflicts.
- Dependencies/integration: exercises Clang Sema OpenMP clause validation, especially interaction with C++ object model rules and OpenMP data-sharing classification. The tests also cover coexistence with `allocate`, `firstprivate`, and `private` clauses.
- Main expectations: invalid syntax around `lastprivate(...)` is rejected; expressions must name variables; incomplete, threadprivate, shared static data members, or const objects without mutable state are rejected; objects requiring inaccessible copy/assignment operations fail; conflicting data-sharing clauses produce note/error pairs.
- Risks/study notes: diagnostics depend on exact wording and note placement, so even small Sema text changes will require updates. This file is useful for learning the user-facing rule matrix for `lastprivate`, especially the distinction between “const-qualified variable cannot be lastprivate” and the narrower mutable-field exception.
