# Research: sources/llvm-project/clang/test/OpenMP/reverse_messages.cpp

Source group: `group-005910-dd26ea4ff95e`
Grouped report: `Docs/researches/groups/group-005910-dd26ea4ff95e_research.md`

## `sources/llvm-project/clang/test/OpenMP/reverse_messages.cpp`
- Purpose: semantic diagnostics test for invalid `#pragma omp reverse` usage.
- Important symbols/configuration: single `func()` contains negative cases checked with `expected-error`/`expected-warning`; build uses `-fopenmp-version=60`, `-fsyntax-only`, and `-verify`.
- Dependencies: Clang parser/sema for OpenMP directives and loop canonical-form checking.
- Integration role: guards user-facing diagnostics for malformed reverse directives, including missing `for`, unexpected stacked directives, bad loop conditions, unsupported clauses, and ignored trailing tokens.
- Risks: diagnostic wording is part of the contract here, so even harmless rephrasing breaks the test.
- Study notes: the file makes clear `omp reverse` accepts only a directly following `for` loop, rejects clauses like `sizes`, and still enforces canonical OpenMP loop-condition rules.
