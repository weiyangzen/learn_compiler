# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_messages.cpp

Source group: `group-005935-7046df0a23c3`
Grouped report: `Docs/researches/groups/group-005935-7046df0a23c3_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_messages.cpp`
Purpose: general directive-level smoke test for syntax, control-flow restrictions, and unsupported clauses.

Important symbols/configuration:
- Covers extra tokens after pragma, label/goto scope protection, `break`/`return` bans inside the OpenMP region, `default(none)` enforcement, attribute placement, and duplicate `ordered`.
- Includes an invalid top-level standalone `#pragma omp target parallel for simd` outside a loop to confirm directive placement diagnostics.
- Rejects `copyin(pvt)` as an unexpected clause.

Dependencies/integration role:
- Serves as a general Sema sanity file for the combined directive, not tied to one specific clause.
- Confirms basic structured-block and clause-allowlist rules.

Risks:
- Because it mixes many unrelated behaviors, a failure here is only a first signal and usually needs narrowing with more focused files.

Study notes:
- Good starting point before diving into clause-specific tests.
