# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_dist_schedule_messages.cpp

Source group: `group-005858-8a4829a3df9c`
Grouped report: `Docs/researches/groups/group-005858-8a4829a3df9c_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_dist_schedule_messages.cpp`
Purpose: negative test for the `dist_schedule` clause on `#pragma omp distribute parallel for simd`. It validates syntax, required `static` kind selection, optional chunk expression typing, and duplicate-clause rejection.

Important symbols/configuration: run lines pin `-triple x86_64-apple-macos10.7.0`, likely to keep host configuration stable while still testing front-end diagnostics only. `tmain<T,N>` defines locals `b, c, d, e, f, g, k`, a `char **argv`, and static `a`, though only `argc`, `argv`, and `k` materially participate in clause tests. `S1` is a forward declaration used to confirm type names are rejected as values. Cases include malformed `dist_schedule`, empty clauses, missing `static`, extra tokens, non-integral chunk expressions from ternaries yielding `char *`, duplicate `dist_schedule`, and assignment expressions inside the chunk slot.

Dependencies: depends on OpenMP clause parsing/semantic analysis and Clang `-verify`. Template instantiation in the return statement ensures the same diagnostics are checked for both `int` and `char` substitutions.

Integration role: protects the front-end contract for `dist_schedule(static[, chunk])` on the combined distribute directive. Since this clause affects how teams receive loop chunks, the parser and semantic gatekeeping need to reject malformed or non-integral schedules early.

Risks: diagnostics around `argv[1]=2` and the ternary `argc > 0 ? argv[1] : argv[2]` rely on exact type deduction and parse recovery, so wording/order may shift if expression classification changes. The deliberate use of extra `)` also makes the test sensitive to token-recovery behavior.

Study notes: this file is mostly about clause-shape validation rather than scheduling semantics. The important invariant is that only `static` is accepted here, and any optional chunk expression must still satisfy ordinary integral-expression typing rules.
