# Research: sources/llvm-project/clang/test/OpenMP/tile_messages.cpp

Source group: `group-006017-1da0ca39465b`
Grouped report: `Docs/researches/groups/group-006017-1da0ca39465b_research.md`

## `sources/llvm-project/clang/test/OpenMP/tile_messages.cpp`
- Purpose: negative parser/Sema test suite for `#pragma omp tile` under `-fsyntax-only -Wuninitialized -verify`.
- Important coverage: missing/malformed `sizes` clauses, zero/non-integral sizes, duplicate or unexpected clauses, non-`for` statements, insufficient nested loops for multi-size tiles, non-canonical loop conditions, non-invariant bounds, and template instantiation diagnostics for value/type-dependent sizes.
- Integration role: freezes user-facing diagnostics for the OpenMP tile directive and crash-proofing (`GH139073` undeclared identifier case); risk is deliberate dependence on exact wording and source locations. Study note: template cases show that dependent expressions are still checked for positivity once instantiated.
