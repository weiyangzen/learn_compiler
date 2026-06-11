# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_dist_schedule_messages.cpp

Source group: `group-005958-ea66087c660b`
Grouped report: `Docs/researches/groups/group-005958-ea66087c660b_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_dist_schedule_messages.cpp`

Purpose: negative Clang regression test for OpenMP parsing/semantic diagnostics on `#pragma omp target teams distribute parallel for simd dist_schedule(...)`. It verifies that malformed or invalid `dist_schedule` clauses produce the expected diagnostics under both full OpenMP (`-fopenmp`) and SIMD-only parsing (`-fopenmp-simd`).

Important symbols/configuration:
- `// RUN: %clang_cc1 -verify -fopenmp %s -Wuninitialized`
- `// RUN: %clang_cc1 -verify -fopenmp-simd %s -Wuninitialized`
- `foo()` provides a trivial loop body so pragma handling is the only thing under test.
- `struct S1;` is intentionally incomplete and only declared, letting the test trigger "`does not refer to a value`" notes/errors.
- `template <class T, int N> T tmain(T argc)` duplicates the pragma cases in a templated context, forcing diagnostics through instantiation for both `T=int` and `T=char`.
- `main(int argc, char **argv)` repeats the same cases in a non-template context.
- `expected-error`, `expected-warning`, and `expected-note` comments are the actual assertions consumed by Clang’s `-verify` test mode.

Dependencies:
- Depends on Clang’s cc1 test driver and `-verify` comment-based diagnostic matcher.
- Exercises OpenMP directive parsing/semantic analysis for the combined directive `target teams distribute parallel for simd`.
- Uses ordinary C++ typing rules to provoke semantic failures: `char *` in chunk expressions, assignment expression `argv[1]=2`, incomplete type name `S1`, duplicate `dist_schedule` clauses.

Integration role:
- Sits in `clang/test/OpenMP`, so its role is compiler front-end conformance/regression coverage rather than runtime behavior.
- Covers both syntax errors (`missing '('`, `missing ')'`, missing `static`) and semantic restrictions (`integral or unscoped enum type`, duplicate clause prohibition).
- The template instantiations at the return line ensure the templated test body is actually instantiated and that notes point back to those instantiations.

Risks:
- Highly brittle to diagnostic wording changes; even small text adjustments in parser/Sema messages can break the test.
- Some cases assert multiple diagnostics on one pragma line, so changes in recovery behavior or diagnostic ordering may require updates.
- `expected-error2` / `expected-error3` style suffixes indicate multiple independent diagnostics on similar lines; these are easy to destabilize if parser recovery changes.

Study notes:
- `dist_schedule` here appears to only accept `static` and an optional integral chunk expression; every negative case is organized around violating that contract.
- The duplicated coverage in `tmain` and `main` is intentional: it checks behavior both before and during template instantiation.
- `-Wuninitialized` is enabled but not the focus; local variables like `z` exist mainly to form expressions such as `z+1` / `1+z` inside pragma clauses.
