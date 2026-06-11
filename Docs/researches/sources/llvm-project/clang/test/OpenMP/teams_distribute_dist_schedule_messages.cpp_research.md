# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_dist_schedule_messages.cpp

Source group: `group-005988-2e1f7478abb0`
Grouped report: `Docs/researches/groups/group-005988-2e1f7478abb0_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_dist_schedule_messages.cpp`
Purpose: parser/sema diagnostic test for invalid `dist_schedule` clause forms on `teams distribute` and `distribute`.

Important symbols/configuration:
- `foo()` is the loop body sink.
- `tmain<T, N>` and `main()` duplicate the same invalid pragma patterns in template and non-template contexts.
- `struct S1;` is intentionally incomplete and used to trigger “does not refer to a value”.
- `namespace GH139266 { void f(); }` adds a targeted regression for zero chunk size: `dist_schedule(static, 0)`.
- `// expected-error`, `expected-warning`, and instantiation `expected-note` comments drive `-verify`.

Dependencies:
- Clang `-cc1 -verify` diagnostic testing with both `-fopenmp` and `-fopenmp-simd`.
- OpenMP parser/sema for `dist_schedule`.

Integration role:
- Guards syntax rules: missing parentheses, missing `static`, missing expressions, unmatched `)`, duplicate `dist_schedule` clauses.
- Guards semantic rules: chunk expression must be integral/unscoped enum, must name a value, and must be strictly positive.
- Ensures template instantiations surface the same diagnostic behavior for dependent and non-dependent cases.

Risks:
- Diagnostic text is intentionally exact, so wording changes in parser/sema will break the test.
- Some cases intentionally trigger multiple diagnostics from one pragma, which can be fragile if recovery behavior changes.

Study notes:
- The file distinguishes parse failures from semantic failures cleanly by varying only one clause detail at a time.
- `argv[1] = 2` is a useful mixed test: it simultaneously stresses parse recovery and non-integral type checking.
- GH139266 is a narrow regression anchor showing that `0` is rejected as a chunk even when syntax is otherwise valid.
