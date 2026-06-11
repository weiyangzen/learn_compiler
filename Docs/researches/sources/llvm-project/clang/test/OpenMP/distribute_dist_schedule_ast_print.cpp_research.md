# Research: sources/llvm-project/clang/test/OpenMP/distribute_dist_schedule_ast_print.cpp

Source group: `group-005850-50f7409d302d`
Grouped report: `Docs/researches/groups/group-005850-50f7409d302d_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_dist_schedule_ast_print.cpp`
- Purpose: AST-print regression test for `dist_schedule(static[, chunk])` on `#pragma omp distribute`, including standalone distribute and `target`/`teams` nesting.
- Important symbols/configuration: `foo`, template `tmain<T, N>`, static variable `a`, and `main`; test runs with `-ast-print`, PCH reuse, plain OpenMP, and `-fopenmp-simd`.
- Visible print contracts:
  - `dist_schedule(static,10)` is normalized to `dist_schedule(static, 10)`.
  - variable chunk arguments (`a`, `b`) are preserved textually.
  - nested directive stacks are reproduced in order: `target`, `teams`, then `distribute`.
  - loop bodies are pretty-printed with normalized spacing.
  - a plain `#pragma omp distribute` without `dist_schedule` is preserved.
- Dependencies: `%clang_cc1 -ast-print`, `FileCheck`, and PCH include/reprint flow.
- Integration role: this guards AST serialization/printing fidelity for OpenMP clauses, useful for parser round-trips and PCH stability rather than runtime semantics.
- Risks: formatting-sensitive. Pretty-printer whitespace, brace/statement formatting, or clause canonicalization changes will trip the checks even if the AST is semantically unchanged.
- Study notes: compare constant chunk arguments versus captured variables to see what the AST printer canonicalizes and what it leaves source-like.
