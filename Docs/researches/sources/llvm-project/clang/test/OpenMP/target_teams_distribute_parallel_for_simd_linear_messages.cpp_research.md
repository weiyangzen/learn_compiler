# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_linear_messages.cpp

Source group: `group-005961-53ab47e21967`
Grouped report: `Docs/researches/groups/group-005961-53ab47e21967_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_linear_messages.cpp`
- Purpose: validates parsing and semantic restrictions for the `linear` clause on `target teams distribute parallel for simd`, especially that distribute-associated loops only allow loop iteration variables.
- Configuration: `// RUN:` matrix covers normal OpenMP and simd-only mode, plus OpenMP 5.2-specific expectations via `omp52`.
- Important symbols: `xxx` exercises uninitialized linear-step warnings; `test_linear_colons()` stresses colon parsing and nested-name-specifier confusion; templates `test_template`, `test_warn`, and `foomain`; classes `S1`..`S5`; threadprivate `h` and namespace alias `C::x`.
- Coverage focus: syntax errors, bad step expressions, non-integral/non-pointer linear vars, incomplete types, threadprivate bans, misuse of class/static names, and explicit rejection of non-iteration variables on distribute directives.
- Dependencies: depends on Clang’s OpenMP loop classification, C++ name lookup, and warning paths for zero or uninitialized linear steps.
- Integration role: constrains `linear` semantics for this composite directive so future changes to generic `simd`/`for` handling do not accidentally relax distribute-specific restrictions.
- Risks: diagnostic expectations combine parser and semantic failures on the same line; name lookup diagnostics like `did you mean 'B::ib'` can shift easily.
- Study notes: compared with plain `simd` tests, this file highlights that the composite directive inherits stricter distribute-loop rules, not just generic `linear` clause syntax.
