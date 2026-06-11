# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_default_messages.cpp

Source group: `group-005935-7046df0a23c3`
Grouped report: `Docs/researches/groups/group-005935-7046df0a23c3_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_default_messages.cpp`
Purpose: validates `default(...)` clause diagnostics for `target parallel for simd`.

Important symbols/configuration:
- Tests malformed syntax, duplicate `default`, invalid keywords, and `default(none)` data-sharing enforcement.
- Version-gated `OMP50` block checks that `default(firstprivate)` and `default(private)` are rejected before OpenMP 5.1.
- Uses nested `#pragma omp parallel default(none)` plus target directive to confirm outer data-sharing context still matters.

Dependencies/integration role:
- Exercises clause parsing plus data-sharing analysis for combined target/parallel/simd semantics.
- Depends on OpenMP version gating in Clang Sema.

Risks:
- Version-gated diagnostics can drift if OpenMP feature tables move.
- This file assumes exact wording for explicit data-sharing failures.

Study notes:
- Useful for understanding that `default(none)` enforcement still applies even on combined target constructs.
