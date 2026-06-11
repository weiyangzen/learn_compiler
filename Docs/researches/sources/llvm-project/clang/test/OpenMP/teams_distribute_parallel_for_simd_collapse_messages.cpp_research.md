# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_collapse_messages.cpp

Source group: `group-006000-9fd7368301ad`
Grouped report: `Docs/researches/groups/group-006000-9fd7368301ad_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_collapse_messages.cpp`

- Purpose: parser/semantic diagnostics test for the `collapse` clause on `teams distribute parallel for simd`, under both `-fopenmp` and `-fopenmp-simd`, across pre-C++11 and C++11 modes.
- Important symbols:
  - `tmain<T, S, N, ST>()` is a template harness used to trigger dependent and instantiated diagnostics.
  - `foobool(int)` provides a non-ICE boolean-producing expression for invalid `collapse(...)` arguments.
  - Forward declarations `struct S1;` and `struct S1`/template parameter `S` are used to test non-value clause arguments.
- Diagnostic coverage:
  - Syntax failures: missing `(`, empty `()`, missing `)`, extra trailing tokens.
  - Semantic failures: non-constant expressions, non-integral expressions, non-positive values, duplicate `collapse` clauses, wrong statement kind after pragma, and too few nested loops for the requested collapse depth.
  - Version-sensitive messaging is checked with `#if __cplusplus >= 201103L`.
  - Template instantiation notes are intentionally exercised for deferred diagnostics.
- Dependencies/integration role:
  - Depends on Clang’s `-verify` comment format; the file is an executable spec for exact diagnostic wording and note locations.
  - Validates that the combined directive applies the same `collapse` rules in both OpenMP and OpenMP-SIMD parsing paths.
- Risks:
  - Diagnostic text is intentionally exact, so wording churn in parser/sema will break the test.
  - Some cases stack multiple expected errors/notes on one pragma; small parser recovery changes can shift counts or locations.
  - Template-instantiation cases are harder to maintain because one upstream change can affect both primary and instantiated diagnostics.
- Study notes:
  - Good reference for which `collapse` arguments must be integral constant expressions and strictly positive.
  - The “expected N for loops” checks show where Sema validates collapsed loop depth after parsing the clause.
