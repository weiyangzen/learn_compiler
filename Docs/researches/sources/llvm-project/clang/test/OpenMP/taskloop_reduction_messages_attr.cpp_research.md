# Research: sources/llvm-project/clang/test/OpenMP/taskloop_reduction_messages_attr.cpp

Source group: `group-005982-38e3558d9f95`
Grouped report: `Docs/researches/groups/group-005982-38e3558d9f95_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_reduction_messages_attr.cpp`
- Purpose/config: attribute-syntax mirror of the prior reduction diagnostics using `[[omp::directive(... )]]` and `[[omp::sequence(... )]]`.
- Important symbols/dependencies: reuses nearly the same class/value setup and error expectations, but validates OpenMP attribute parsing instead of pragma parsing, including threadprivate attributes and combined-sequence forms.
- Integration/risk/study notes: ensures attribute spelling reaches the same Sema paths and emits equivalent diagnostics; good study file for confirming pragma/attribute parity and for spotting any gaps specific to `omp::sequence`.
