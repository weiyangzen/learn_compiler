# Research: sources/llvm-project/clang/test/OpenMP/for_simd_linear_messages.cpp

Source group: `group-005872-e7e3e4943a18`
Grouped report: `Docs/researches/groups/group-005872-e7e3e4943a18_research.md`

## `sources/llvm-project/clang/test/OpenMP/for_simd_linear_messages.cpp`
Purpose: diagnostics for `linear(...)` on `omp for simd`, including step expressions, type restrictions, threadprivate exclusion, and OpenMP 5.2 `step(...)` syntax.

Important symbols/configuration: `RUN:` lines include an extra OpenMP 5.2 mode with `OMP52`. `test_linear_colons` stresses `:` vs `::` parsing. `test_template` and `test_warn` validate integral/pointer-only linear variables and zero-step warnings. `foomain`/`main` cover dependent references, invalid classes, `threadprivate`, and multiple step-specifier errors in 5.2.

Dependencies: OpenMP parser, constant-expression and name lookup, version-aware `linear` syntax handling, data-sharing analysis, and `-verify`. `B::ib`, `B::bfoo`, namespace aliases, and templates are there to stress lookup and dependent parsing.

Integration role: guards the compiler’s handling of linear induction-like variables, especially transition from older `linear(x: 4)` syntax printing/parsing to 5.2 `step(...)`-aware rules, while preserving classic restrictions on type and sharing.

Risks: colon parsing is fragile in C++. Versioned syntax support means small parser changes can flip diagnostics across `OMP52` and default modes. Reference variables (`j`) and dependent steps are also easy places for regressions.

Study notes: linear semantics here are mostly about “can this variable advance predictably with iteration?” Hence the strict integral/pointer restriction, zero-step warning, and prohibition on threadprivate/class objects.
