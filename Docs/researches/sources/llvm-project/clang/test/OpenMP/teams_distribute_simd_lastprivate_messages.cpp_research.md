# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_lastprivate_messages.cpp

Source group: `group-006010-8b57ee35119d`
Grouped report: `Docs/researches/groups/group-006010-8b57ee35119d_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_lastprivate_messages.cpp`
- Purpose: Negative/diagnostic test for parsing and semantic validation of `lastprivate` on `teams distribute simd`.
- Important symbols/configuration: Uses small class matrix `S1`-`S6` to trigger incomplete-type, constness, inaccessible constructor, inaccessible assignment, and static-data-member cases. `h` and `A::x` are `threadprivate`. `foomain<I, C>` replays many diagnostics through template instantiation; `main()` covers non-template diagnostics. `RUN:` lines cover both `-fopenmp` and `-fopenmp-simd`, with OpenMP 4.5 and default mode.
- Dependencies: Relies on Clang `-verify` comments (`expected-error`, `expected-note`) and OpenMP parsing/semantic analysis; no runtime/codegen behavior is tested here.
- Integration role: Guards frontend diagnostics for malformed clauses and invalid variable categories in `lastprivate`, including:
  - syntax errors such as missing parentheses/expressions;
  - non-variables and expressions used as clause arguments;
  - incomplete, const, shared-static, threadprivate, private, and firstprivate conflicts;
  - class-type requirements for accessible copy/assignment operations.
- Risks: Diagnostic wording is part of the contract here, so parser or Sema message edits can require large churn. Some tests intentionally stack multiple diagnostics on one pragma, which can be sensitive to recovery-order changes.
- Study notes:
  - `lastprivate(conditional: ...)` is intentionally rejected here as undeclared-identifier syntax in this directive context.
  - Array and reference forms are explicitly covered (`ba`, `ca`, `da`, `j`).
  - The test distinguishes “const-qualified variable cannot be lastprivate” from the narrower “without mutable fields cannot be lastprivate.”
  - Template instantiation at the end (`foomain<S4, S5>`) ensures delayed semantic errors still surface with correct notes.
