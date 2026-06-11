# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_dist_schedule_messages.cpp

Source group: `group-005945-6260637cedb7`
Grouped report: `Docs/researches/groups/group-005945-6260637cedb7_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_dist_schedule_messages.cpp`
Purpose: parser/sema diagnostics test for invalid `dist_schedule` clauses on `#pragma omp target teams distribute`.

Important symbols/configuration:
- Built with `-verify` under both `-fopenmp` and `-fopenmp-simd`; diagnostics are the product under test.
- `foo()`, `foobool()`, incomplete type `S1`, and template `tmain<T, N>` provide contexts for bad clause arguments.
- `expected-error`, `expected-warning`, and `expected-note` annotations encode the required compiler diagnostics, including template-instantiation notes from `main()`.

Dependencies and integration role:
- Depends on Clang’s OpenMP pragma parser, semantic checks for clause forms, and the `-verify` test harness.
- Exercises both non-template and template contexts so diagnostics are checked for direct code and instantiated code paths.
- Covers malformed syntax and semantic misuse:
  - missing `(` after `dist_schedule`
  - missing/empty schedule kind
  - missing `)`
  - missing chunk expression
  - non-`static` schedule token
  - duplicate `dist_schedule` clauses
  - non-value reference to incomplete type `S1`
  - non-integral chunk expressions (`char *`)
  - malformed assignment expression inside clause

Risks:
- Diagnostic text is intentionally exact, so wording changes in parser/sema can break the test even if behavior is still correct.
- Template coverage multiplies diagnostics; the `expected-error2/3` annotations are sensitive to how many instantiations emit the same error.
- This file checks errors only, not successful lowering or runtime semantics.

Study notes:
- Use this file to understand the front-end contract for `dist_schedule`: the only accepted kind here is `static`, and any chunk expression must be integral or unscoped enum.
- The final `main()` return line is important because it forces both `tmain<int, 5>` and `tmain<char, 1>` instantiations, which is why some diagnostics are annotated to occur multiple times.
