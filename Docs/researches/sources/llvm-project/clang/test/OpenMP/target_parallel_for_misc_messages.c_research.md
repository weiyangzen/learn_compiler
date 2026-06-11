# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_misc_messages.c

Source group: `group-005934-698c827da398`
Grouped report: `Docs/researches/groups/group-005934-698c827da398_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_misc_messages.c`
Purpose: C-mode catchall for baseline syntax/semantic errors on `target parallel for`, separate from the C++-heavy clause files.

Important symbols/configuration: `test_no_clause`, `test_branch_protected_scope`, `test_invalid_clause`, `test_non_identifiers`, `test_collapse`, `test_private`, `test_lastprivate`, `test_firstprivate`, and `test_loop_messages` each isolate one family of checks. `collapse` coverage is broad: missing parens, non-ICE values, nonpositive values, insufficient loop nesting, and invalid close nesting with inner `omp for reduction`.

Dependencies/integration role: pure `-fsyntax-only -verify` front-end test for both `-fopenmp` and `-fopenmp-simd`. It validates parser recovery and core sema rules in C, complementing the C++ files.

Risks/study notes: this file mixes directive parsing with structured-block legality and loop canonical-form checks, so failures may stem from different subsystems. The collapse section is a good reference for how Clang reports both clause errors and downstream “expected N for loops” errors from the same directive.
