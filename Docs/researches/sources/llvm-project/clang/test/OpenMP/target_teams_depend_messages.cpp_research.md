# Research: sources/llvm-project/clang/test/OpenMP/target_teams_depend_messages.cpp

Source group: `group-005943-e7e3cfb61947`
Grouped report: `Docs/researches/groups/group-005943-e7e3cfb61947_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_depend_messages.cpp`
- Purpose: diagnostics coverage for `depend(...)` on `target teams`, including grammar errors, invalid dependence objects, array-section rules, and OpenMP-version-specific accepted keywords.
- Important configuration: runs under OpenMP 4.5, 5.0, and 5.1 for both `-fopenmp` and `-fopenmp-simd`, with multiple verify prefixes (`omp4`, `omp5`, `omp51`).
- Important symbols: `foobool`, incomplete type `S1`, custom `vector` with `operator[]`, vector type `V`, and deliberately bad `arr = x` initialization create diverse invalid operand forms.
- Clause coverage: missing parentheses/colons, unsupported kinds like `source`, malformed comma usage, non-lvalues, incomplete types, assignments in dependence expressions, array-section syntax errors, negative/zero lengths, nested sections, unknown-bound arrays, and valid complex section cases like `argv[ : argc][1 : argc - 1]`.
- Dependencies/integration: targets the OpenMP parser plus semantic checks for addressability, array-section inference, and versioned dependence-kind tables.
- Risks: exact error strings and parsing recovery paths are intentionally pinned; changes in diagnostics policy can cause broad churn.
- Study notes: this file is valuable for understanding what Clang considers a legal dependence locator versus merely an expression, especially around array shaping and lvalue requirements.
