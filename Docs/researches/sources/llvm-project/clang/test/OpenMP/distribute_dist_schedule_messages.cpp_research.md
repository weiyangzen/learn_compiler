# Research: sources/llvm-project/clang/test/OpenMP/distribute_dist_schedule_messages.cpp

Source group: `group-005850-50f7409d302d`
Grouped report: `Docs/researches/groups/group-005850-50f7409d302d_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_dist_schedule_messages.cpp`
- Purpose: negative test for `dist_schedule` clause parsing and semantic validation on `#pragma omp distribute`.
- Important symbols/configuration: helper `foo`, `foobool`, incomplete type `S1`, template `tmain<T, N>`, local uninitialized `z`, and `main`; executed under both `-fopenmp` and `-fopenmp-simd`.
- Diagnostic coverage visible in the source:
  - missing `(` after `dist_schedule`
  - missing/invalid schedule kind where `static` is required
  - missing closing `)` and missing chunk expressions
  - invalid chunk expressions of nonintegral type (`char *`)
  - duplicate `dist_schedule` clauses
  - misuse of type name `S1` as a value
  - assignment expression parsing failures inside the clause
- Dependencies: Clang `-verify` matching, Apple x86_64 target triple, and warning surface `-Wuninitialized`.
- Integration role: this protects the front-end contract that `distribute` currently only accepts `dist_schedule(static[, chunk])`, and that chunk expressions obey normal OpenMP integral-expression rules across template instantiations.
- Risks: exact error wording and multiplicity are pinned. The `argv[1]=2` cases are especially brittle because parser recovery and type-check ordering can change which diagnostics appear first or how many are emitted.
- Study notes: the template body duplicates `main`’s invalid forms, which is useful for distinguishing immediate parse errors from instantiation-time semantic errors.
