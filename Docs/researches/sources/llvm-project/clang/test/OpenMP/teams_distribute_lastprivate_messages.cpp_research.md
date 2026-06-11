# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_lastprivate_messages.cpp

Source group: `group-005990-7d18a0504cd5`
Grouped report: `Docs/researches/groups/group-005990-7d18a0504cd5_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_lastprivate_messages.cpp`
- Purpose: semantic diagnostics test for `teams distribute lastprivate`, especially parser errors, invalid clause operands, data-sharing conflicts, and class-type legality.
- Important symbols/configuration: helper types deliberately encode failure modes: incomplete `S1`, mutable/static/const members in `S2`, private assignment in `S3`, private constructors in `S4/S5/S6`, and `threadprivate` variable `h`. `foomain<I,C>()` forces template-instantiation diagnostics; RUN lines check both OpenMP 4.5 and 5.1 under `-fopenmp` and `-fopenmp-simd`.
- Dependencies: uses `-verify` comments (`expected`, `omp45`, `omp51`) as the oracle. Depends on OpenMP clause parsing and semantic checks for `target`, `teams distribute`, `lastprivate`, `private`, `firstprivate`, and `allocate`.
- Integration role: guards front-end Sema behavior for legal lastprivate operands and for interactions with constness, references, static data members, threadprivate storage, and mutually exclusive data-sharing clauses.
- Risks: diagnostic wording is part of the test contract, so even small message edits can break it. Template-instantiation notes and access-control errors are particularly sensitive because multiple candidate diagnostics can appear.
- Study notes: compare `foomain` with `main`: the same categories are exercised in templated and non-templated contexts. The file also captures nuanced distinctions such as “const-qualified variable without mutable fields cannot be lastprivate” vs plain “const-qualified variable cannot be lastprivate”.
