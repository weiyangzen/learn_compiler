# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_collapse_messages.cpp

Source group: `group-005987-c5eb3d786acf`
Grouped report: `Docs/researches/groups/group-005987-c5eb3d786acf_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_collapse_messages.cpp`
Purpose: Front-end diagnostics test for malformed or semantically invalid `collapse(...)` clauses on `#pragma omp teams distribute` under `target`, including template-instantiated cases.

Important symbols/configuration:
- `RUN:` lines cover `-fopenmp` and `-fopenmp-simd` across default, C++98, and C++11 modes; wording differences are intentionally tested.
- Helper symbols: `foo()`, `foobool(int)`, forward-declared `struct S1`, and template `tmain<T, S, N, ST>()`.
- The file stresses parser and semantic checks for:
  - missing parentheses or expressions,
  - non-constant expressions (`argc`, `foobool(argc)`),
  - non-positive values (`ST`, `-5`, template `N` when negative),
  - duplicate `collapse` clauses,
  - non-value names (`S`, `S1`),
  - wrong statement shape after the directive (`foo()` instead of loops),
  - mismatch between collapse count and number of following loops.
- `expected-error`, `expected-warning`, and `expected-note` annotations encode the exact compiler contract.

Dependencies/integration role:
- Depends on Clang’s pragma parser, constant-expression evaluator, OpenMP semantic analysis, and template instantiation diagnostic machinery.
- Serves as a conformance guard for both direct parsing and delayed diagnostics originating from template substitution.

Risks:
- Diagnostic text is intentionally exact, so this test is fragile to wording changes.
- Some expectations are language-mode-specific (`integral constant expression must have integral or unscoped enumeration type` in C++11+ vs older generic wording).
- Template cases combine parse, semantic, and instantiation notes, so even benign refactors in diagnostic emission order can break checks.

Study notes:
- This file is about clause validation, not loop lowering.
- The most important semantic rule exercised is that `collapse(N)` requires a strictly positive integral constant expression and exactly `N` perfectly nested loops after the directive.
- The nested `collapse(collapse(...` case is useful for understanding parser recovery behavior when pragma syntax is badly malformed.
