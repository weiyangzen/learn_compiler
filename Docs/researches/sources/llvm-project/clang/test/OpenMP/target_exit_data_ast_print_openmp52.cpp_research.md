# Research: sources/llvm-project/clang/test/OpenMP/target_exit_data_ast_print_openmp52.cpp

Source group: `group-005923-71cb95f59a26`
Grouped report: `Docs/researches/groups/group-005923-71cb95f59a26_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_exit_data_ast_print_openmp52.cpp`
Purpose: Narrow AST-printer coverage for the OpenMP 5.2 default map-type behavior on `target exit data`.

Important symbols/configuration: The test uses `map(i_def)` / `map(a_def)` / `map(b_def)` and checks they print back as `map(from: ...)`. It also keeps explicit `map(from: ...)` cases alongside the defaulted ones.

Dependencies/integration role: Protects spec-version-dependent pretty-printing logic for implicit map-type insertion. PCH reuse is included to ensure the behavior survives serialization.

Risks/study notes: The key semantic encoded here is that bare `map(var)` on `target exit data` is normalized to `from` in OpenMP 5.2. This is a small but important versioned behavior change.
