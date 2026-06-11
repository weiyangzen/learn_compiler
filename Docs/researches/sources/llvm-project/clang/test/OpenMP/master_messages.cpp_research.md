# Research: sources/llvm-project/clang/test/OpenMP/master_messages.cpp

Source group: `group-005879-664a94caebdb`
Grouped report: `Docs/researches/groups/group-005879-664a94caebdb_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_messages.cpp`
Purpose: semantic diagnostics for the plain `master` directive. It covers unsupported clauses, extra-token recovery, required statement presence, illegal close nesting, and structured-block jump restrictions.
Important symbols/configuration: `xxx` checks uninitialized warning propagation inside master; `main` checks nesting inside `for`, `sections`, `single`, and ordered loops; `foo()` checks `goto` into/out of structured blocks. Both `-fopenmp` and `-fopenmp-simd` are used.
Dependencies/integration: exercises OpenMP region nesting rules, structured block constraints, directive clause validation, and regular C/C++ control-flow diagnostics annotated with OpenMP notes. It is mostly Sema-only.
Risks/study notes: jump diagnostics combine generic structured-block rules with OpenMP-specific notes, so reordering diagnostics may break the test. This is the basic rulebook for where `master` may appear.
