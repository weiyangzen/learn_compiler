# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_messages.cpp

Source group: `group-005934-698c827da398`
Grouped report: `Docs/researches/groups/group-005934-698c827da398_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_messages.cpp`
Purpose: general diagnostic coverage for `target parallel for` outside clause-specific files, especially malformed directive tails, control-flow restrictions, data-sharing defaults, and clause availability by OpenMP version.

Important symbols/configuration: `xxx` checks uninitialized-use analysis inside the region; `pvt` plus `threadprivate` supports `copyin` rejection; `test_ordered()` isolates `ordered`/`order` clause semantics and version gating (`omp45`, `omp50`, `omp51`). `main` intentionally uses labels, `goto`, `break`, `return`, stray tokens, and `default(none)` to validate structural restrictions.

Dependencies/integration role: uses `%clang_cc1 -verify` with `-std=c++11`, `-fopenmp`/`-fopenmp-simd`. It verifies that this combined directive rejects invalid clauses and enforces OpenMP structured-block rules.

Risks/study notes: several expectations are tied to precise parser recovery behavior, such as “extra tokens ... are ignored.” The `order(...)` coverage is especially version-sensitive: unsupported in 4.5, partially constrained in 5.x, and duplicate-clause behavior changes in 5.1.
