# Research: sources/llvm-project/clang/test/OpenMP/unimplemented_clause_messages.cpp

Source group: `group-006017-1da0ca39465b`
Grouped report: `Docs/researches/groups/group-006017-1da0ca39465b_research.md`

## `sources/llvm-project/clang/test/OpenMP/unimplemented_clause_messages.cpp`
- Purpose: verifies rejection of OpenMP 6.0/5.1 features that Clang does not implement here, under both `-fopenmp` and `-fopenmp-simd`.
- Important symbols/configuration: tests unsupported `induction(...)`, `apply(...)` on `tile`, nested `apply`, and `taskgraph`; `omp60-*` and `omp51-*` prefixes split expected diagnostics by language version.
- Integration role: protects diagnostic behavior for future-in-spec but not-yet-supported clauses/directives, while also proving implemented `tile sizes(10)` still passes. Risk: once support lands, these tests must be retired or inverted. Study note: extra-token warnings matter here because the parser currently treats these clauses as unexpected syntax attached to otherwise known directives.
