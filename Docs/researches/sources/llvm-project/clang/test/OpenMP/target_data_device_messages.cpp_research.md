# Research: sources/llvm-project/clang/test/OpenMP/target_data_device_messages.cpp

Source group: `group-005919-19638bf3c3c5`
Grouped report: `Docs/researches/groups/group-005919-19638bf3c3c5_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_data_device_messages.cpp`
- Purpose: parser/sema diagnostics for malformed or invalid `device(...)` clauses on `target data`.
- Important symbols/config:
  - Covers missing parentheses, empty expressions, unmatched parens, duplicate `device` clauses, non-integral expressions, type-name misuse (`S1`), and invalid negative constants.
  - Explicitly accepts `-2` (`omp_invalid_device`) and `-1` (`omp_initial_device`).
  - `device(ancestor: -10u)` is rejected here as undeclared identifier syntax, showing this directive does not accept that form.
- Dependencies: Clang diagnostic verifier, OpenMP clause parsing/sema.
- Integration role: locks in user-facing diagnostics and accepted constant values for `device`.
- Risks: diagnostic wording and note locations are part of the contract here; sema refactors can cause churn.
- Study notes: this file documents the accepted semantic domain for `target data device(...)` more clearly than the codegen tests.
